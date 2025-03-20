- Line 2: Defines the namespace for this controller.
- Line 5: Imports the Post model to interact with the posts database table.
- Line 6: Imports the Request class to handle HTTP requests.
- Line 10: Deletes a post only if the authenticated user is the owner of that post.
- Line 11: Checks if the logged-in user is the post owner.
- Line 12: Deletes the post from the database.
- Line 14: Redirects the user back to the homepage after deletion.
- Line 17-20: Updates a post only if the logged-in user is the owner.
- Line 22-25: Ensures the title and body fields are required.
- Line 27-28: Removes any HTML tags to prevent script injections.
- Line 30: Updates the post in the database.
- Line 31: Redirects the user back to the homepage after updating the post.
- Line 34-40: 
  - Displays the post edit page, but only if the logged-in user is the owner.
  - If not the owner, redirects to the homepage.
  - Returns the edit-post view, passing the post data to be edited.
- Line 42-53:
  - Handles new post creation.
  - Validates the title and body fields.
  - Sanitizes input using `strip_tags()`.
  - Assigns the logged-in user's ID (`auth()->id()`) to the new post.
  - Creates the post in the database (`Post::create($incomingFields)`).
  - Redirects to the homepage after post creation.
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