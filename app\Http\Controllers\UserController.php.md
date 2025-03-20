- Line 3: Defines the namespace for this controller.
- Line 5: Imports the `User` model to interact with the `users` database table.
- Line 6: Imports the `Request` class to handle HTTP requests.
- Line 7: Imports `Rule` to enforce unique constraints during
- Line 12-16: Validates user input, ensuring `loginname` and `loginpassword` are provided.
- Line 18-20:
  - Attempts authentication using `name` and `password`.
  - If authentication is successful, regenerates the session for security reasons (prevents session fixation attacks).
- Line 22: Redirects the user to the homepage after login.
- Line 25 -28:
  - Logs the user out using `auth()->logout()`.
  - Redirects to the homepage after logging out.
- Line 30: Validates user input for registration
- Line 31-35: 
  - `name` → Required, must be between 3-10 characters, and unique in the `users` table.
  - `email` → Required, must be a valid email format, and unique in the `users` table.
  - `password` → Required, must be between 4-200 characters.
- Line 36: Hashes the password using bcrypt() for security.
- Line 37: Creates a new user in the database with the validated input.
- Line 38: Automatically logs the user in after successful registration.
- Line 39: Redirects to the homepage after registration.

```php
1 <?php
2
3 namespace App\Http\Controllers;
4
5 use App\Models\User;
6 use Illuminate\Http\Request;
7 use Illuminate\Validation\Rule;
8
9 class UserController extends Controller
10 {
11
12    public function login(Request $request){
13        $incomingFields = $request->validate([
14            'loginname' => 'required',
15            'loginpassword' => 'required'
16        ]);
17
18        if (auth()->attempt(['name' => $incomingFields['loginname'], 'password' => $incomingFields['loginpassword']])) {
19            $request->session()->regenerate();
20        }
21
22        return redirect('/');
23    }
24
25    public function logout(){
26        auth()->logout();
27        return redirect("/");
28    }
29
30    public function register(Request $request ){
31        $incomingFields = $request->validate([
32            'name' => ['required', 'min:3', 'max:10', Rule::unique('users', 'name')],
33            'email' => ['required', 'email', Rule::unique('users', 'email')],
34            'password' => ['required', 'min:4', 'max:200']
35        ]);
36        $incomingFields['password'] = bcrypt($incomingFields['password']);
37        $user = User::create($incomingFields);
38        auth()->login($user);
39        return redirect('/');
40    }
41 }
```