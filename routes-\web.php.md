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
3 use App\Models\Post;
4 use Illuminate\Support\Facades\Route;
5 use App\Http\Controllers\PostController;
6 use App\Http\Controllers\UserController;
7
8
9 Route::get('/', function () {
10    $posts = [];
11    if (auth()->check()) {
12        $posts = auth()->user()->usersCoolPosts()->latest()->get();
13    }
14    return view('home',['posts' => $posts]);
15 });
16
17 Route::post('/register', [ UserController:: class, 'register']);
18 Route::post('/logout', [ UserController:: class, 'logout']);
19 Route::post('/login', [ UserController:: class, 'login']);
20
21 //  Blog post related routes
22 Route::post('/create-post',[PostController:: class, 'createPost']);
23 Route::get('/edit-post/{post}',[PostController:: class, 'showEditScreen']);
24 Route::put('/edit-post/{post}',[PostController:: class, 'actuallyUpdatePost']);
25 Route::delete('/delete-post/{post}',[PostController:: class, 'deletePost']);
```