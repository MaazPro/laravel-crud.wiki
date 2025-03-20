- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :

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