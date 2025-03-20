Line 2:  Defines the namespace for this controller.
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :
Line :

```php 
1 <?php
2
3 namespace App\Http\Controllers;
4
5 use App\Models\Post;
6 use Illuminate\Http\Request;
7
8 class PostController extends Controller
9 {
10    public function deletePost(Post $post){
11        if (auth()->user()->id === $post['user_id']) {
12            $post-> delete();
13        }
14        return redirect('/');
15    }
16
17    public function actuallyUpdatePost(Post $post, Request $request){
18        if (auth()->user()->id !== $post['user_id']) {
19            return redirect('/');
20        }
21
22        $incomingFields = $request->validate([
23            'title' => 'required',
24            'body' => 'required'
25        ]);
26
27        $incomingFields['title'] = strip_tags($incomingFields['title']);
28        $incomingFields['body'] = strip_tags($incomingFields['body']);
29         
30        $post->update($incomingFields);
31        return redirect('/');
32    }
33
34    public function showEditScreen(Post $post){
35        if (auth()->user()->id !== $post['user_id']) {
36            return redirect('/');
37        }
38
39        return view('edit-post', ['post' => $post]);
40    }
41
42    public function createPost(Request $request){
43        $incomingFields = $request->validate([
44            'title' => 'required',
45            'body' => 'required'
46        ]);
47
48        $incomingFields['title'] = strip_tags($incomingFields['title']);
49        $incomingFields['body'] = strip_tags($incomingFields['body']);
50        $incomingFields['user_id'] = auth()->id();
51        Post::create($incomingFields);
52        return redirect('/');
53    }
54 }
```