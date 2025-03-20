- Line 3: Defines the namespace for this model (`Post`), placing it inside the `App\Models` directory.
- Line 5: Imports Laravel’s Eloquent Model to enable interaction with the database.
- Line 7: Defines the Post model, which represents the posts table in the database.
- Line 9:
  - Specifies which columns can be mass-assigned when creating/updating a post.
  - Prevents mass-assignment vulnerabilities.
  - Only `title`, `body`, and `user_id` can be assigned using `Post::create([...])`.
- Line 11-13:
  - Defines a relationship where a Post belongs to a User.
  - Uses `belongsTo(User::class, 'user_id')` to establish the relationship via `user_id`.
  - Allows fetching the user who created the post using $post->user.

```php
1 <?php
2
3 namespace App\Models;
4
5 use Illuminate\Database\Eloquent\Model;
6
7 class Post extends Model
8 {
9    protected $fillable = ['title', 'body', 'user_id'];
10
11    public function user(){
12        return $this->belongsTo(User:: class, 'user_id');
13    }
14 }
```