# Perfect Cypress Setup

This is a prompt that describes the ultimate (IMHO) Cypress system setup when working with Laravel. AI tools like Claude Code can use this to setup the system.

## Test Philosophy

Cypress tests are inherently susceptible to flakiness — timing issues, server response times, and race conditions can cause intermittent failures. To minimize this risk, we follow a hermetic isolation approach:

Each test is a self-contained island.

- Every test has full ownership of its environment: database state, storage files, and application context
- Tests can drop and rebuild the entire database without affecting other tests
- No test depends on the execution order or side effects of another test
- Each test scenario is URL-addressable, visiting a specific endpoint sets up the exact context needed

This means:

- Tests are deterministic and reproducible
- Failures point to real issues, not environmental quirks
- Developers can instantly reproduce any scenario in a browser by hitting its URL

The tradeoff: Tests take slightly longer to set up their own world. We accept this cost in exchange for reliability.

## Flow & Debugging

A Cypress test does a request to a test route with a test specific PHP seeder that is responsible for prepping the database for the test.

This url can also be opened in the browser by the developer, in that case the database will also be prepped and the developer logged in. The developer will then see a simplistic UI with a button to go to the starting point of the test and a list of key values the Cypress test would also have. Then the developer can manually debug issues in the exact same context as the Cypress test. The **CypressRequest** is responsible for this combined with a blade template.

## Example 'ActivityChat'

The file `cypress/e2e/activity/ActivityChat.cy.jsx` contains multiple test cases used for testing the chat feature on the activity route.

The file `cypress/e2e/activity/ActivityChat.php` contains routes that the Cypress test calls to seed the database for the test scenario.

A Cypress test file always has a matching php file in the same folder that contains the seeding routes. The getTestRoute helper will provide the Cypress test with the correct url based on the name of the file and the key. In this example, the key is `able_to_chat_with_premium_account`.

### Cypress code example

````js
const {getTestRoute} = require("../../support/routeHelper");  
context('Activity - Activity Chat', () => {  
    it('able_to_chat_with_premium_account', () => {
        cy.request({  
            method: 'GET',  
            url: getTestRoute(__filename, 'able_to_chat_with_premium_account'),  
        }).then((response) => {  
            expect(response.status).to.eq(200);  
            
			// Runs test, and uses data from seeder from response.body
			
        });  
    })  
    it('next_test_case', () => {
        cy.request({  
            method: 'GET',  
            url: getTestRoute(__filename, 'next_test_case'),  
        }).then((response) => {  
            expect(response.status).to.eq(200);  
            
			// Runs test for the next test case
        });  
    })
})
````

### Route helper JS code example

````js
function getTestRoute(filePath, postFix = '') {  
    // Strip the base path to match PHP GetRoute::forSeeder() behavior  
    // PHP does: Str::replace(base_path(), '', $callerFile)    // We need to strip everything before '/cypress/'    let relativePath = filePath;  
    const cypressIndex = filePath.indexOf('/cypress/');  
    if (cypressIndex !== -1) {  
        relativePath = filePath.substring(cypressIndex + 1); // +1 to skip the leading slash  
    }  
  
    let value = relativePath + '_' + postFix  
    return value  
        .replace(/\s+/g, '_')                // Replace all spaces with underscores  
        .replace(/([a-z])([A-Z])/g, '$1_$2') // Insert underscores between camelCase  
        .replace('.cy.jsx', '')              // Remove the file extension  
        .replace(/\//g, '_')                 // Replace all slashes with underscores  
        .toLowerCase()  
}  
  
module.exports = { getTestRoute };
````

Define the Cypress routes like this in your routes (web.php):
````php
// You can also create a separate cypress route file and load that depending on your needs
if (app()->environment(['testing'])) {  
    Route::middleware(['web'])->group(function () {  
        $cypressPath = base_path('cypress/e2e');  
        if (is_dir($cypressPath)) {  
            $phpFiles = glob($cypressPath . '/*.php');  
            foreach ($phpFiles as $file) {  
                require $file;  
            }  
            require $cypressPath . '/../routes.php';  
        }  
    });  
}
````

### PHP seeder example

Routes like these should exist for each Cypress test individually set in a PHP file with the same base name as the Cypress test file.

````php
Route::get(\Cypress\Logic\GetRoute::forSeeder('able_to_chat_with_premium_account'), function (Request $request) {

    \Cypress\Logic\DatabaseState::truncate();
    \Cypress\Logic\DatabaseState::setMinimalData();
    
	$user = \Cypress\Logic\CreateUser::create([  
	    'name' => 'Myself that is chatting',  
	    'role_id' => \App\Enums\Role::MEMBER,  
	]);
	
	// Do more seeding here if needed
	
	$activity = CreateActivity::create([
		'title' => 'Premium account can chat'
	]);
  
	// Login as first user and return test data  
	return \Cypress\Logic\CypressRequest::login($user,
	[ 
	    'url' => '/feed', // Location where Cypress will start
	    'activity_title' => $activity->title,
	    'activity_description' => $activity->description,
	    'some_key' => 'something',
	    // More values the Cypress test can use ...
	]); 
});
Route::get(\Cypress\Logic\GetRoute::forSeeder('next_test_case'), function (Request $request) {
 // Seeder for the next test case
});
````

Don't use Laravel factories. Factories introduce unpredictability: they auto-generate random values and silently create related models, making test data hard to reason about. Instead, we use the `Illuminate\Support\Facades\DB`. The DB facade is the most basic method of adding data and also doesn't need to be wrapped with `withoutEvents` to prevent that other cause of invisible behavior that can cost you a lot of debugging time.
### PHP seeder helpers code examples

DatabaseState example for helping clean up the database:
````php
namespace Cypress\Logic;

class DatabaseState  
{  
	// Truncate everything except for migrations table
    public static function truncate()  
    {  
        \Illuminate\Support\Facades\DB::statement('SET FOREIGN_KEY_CHECKS=0;');  
  
        $tables = \Illuminate\Support\Facades\DB::select('SHOW TABLES');  
        $databaseName = \Illuminate\Support\Facades\DB::getDatabaseName();  
  
        foreach ($tables as $table) {  
            $tableName = $table->{'Tables_in_' . $databaseName};  
            if ($tableName !== 'migrations') {  
                \Illuminate\Support\Facades\DB::table($tableName)->truncate();  
            }  
        }  
  
        \Illuminate\Support\Facades\DB::statement('SET FOREIGN_KEY_CHECKS=1;');  
    }  
  
	// Set the absolute minimal data for the application to function
    public static function setMinimalData()  
    {  
		// Only add the most crucial data so that the application can run.
		// If in doubt (add test specific, or here) choose to add in the test.
    }
}
````

Example seeder helper for adding Activities with the required related data:
````php
// This helper is used to not only reduce the lines of code to add an Activity but also make sure that all the required related data is available each time a Cypress test seeder creates an Activity.
class CreateActivity  
{  
    public static function create(array $attributes = []): Activity  
    {  
        $unique = uniqid();  
        $defaults = [  
            'title' => "Activity {$unique}",  
            'description' => "Test activity description for {$unique}",  
            'location' => 'Amsterdam',
            'from' => now()->addDays(7),
            'until' => now()->addDays(7)->addHours(2),
            'created_at' => now(),
            'updated_at' => now(),
        ];
  
        $activityData = array_merge($defaults, $attributes);  
  
        $id = DB::table('activities')->insertGetId($activityData);  
        $activity = Activity::find($id);
        AddMedia::on($activity);  
  
        // Create a chatroom for the activity  
        DB::table('chatrooms')->insert([  
            'room_key' => Arr::get($activityData, 'route_key'),  
            'type' => 'activity',  
            'chatable_id' => $id,  
            'chatable_type' => Activity::class,  
        ]);
  
        return $activity;  
    }  
}
````

CypressRequest example (use for returning at the end of a seeder route) for logging in and passing along data to Cypress JS:
````php
// Make sure the user is logged in and passes on the provided data to the Cypress request. If this is used in the context of a person retrieving this URL in the browser, it will result in rendering the Cypress layout template showing the data providing a link to the test page. The purpose of this is to debug the test for the developer.

class CypressRequest
{
    public static function login($user = null, $data = []): \Illuminate\Http\Response|\Illuminate\Http\JsonResponse
    {
        if (auth()->check()) {  
            auth()->logout();  
        }  
  
        if ($user) {  
            auth()->login($user);  
        }  
  
        $isCypress = str_contains(request()->header('User-Agent'), 'Cypress');  
        if (! $isCypress) {  
            return response()->view('layouts.cypress', ['data' => $data]);  
        }  
  
        return response()->json($data, 200);  
    }  
}
````

CypressRequest needs the layouts.cypress template, this is an example:
````html
<!DOCTYPE html>  
<html>  
<head>  
    <title>Cypress</title>  
</head>  
<body>  
<div style="margin-bottom: 20px;">  
    <button onclick="location.reload();" style="padding: 10px 20px; font-size: 16px; cursor: pointer;">  
        Reload Page  
    </button>  
</div>  
  
@if(isset($data) && is_array($data))  
    @foreach($data as $key => $value)  
        <div>  
            <strong>{{ $key }}:</strong>   
@if($key === 'testUrl' && is_string($value))  
                <a href="{{ $value }}" target="_blank">{{ $value }}</a>  
            @else  
                {{ is_array($value) ? json_encode($value) : $value }}  
            @endif  
        </div>  
    @endforeach  
@else  
    <div>No data available</div>  
@endif  
</body>  
</html>
````
