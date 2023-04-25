<html>
<body>
<!--StartFragment--><h2>For review feature</h2>
<h3>get dormReview</h3>
<pre><code>get user’s review to show all reviews of each dorm
</code></pre>
<p><strong>URL</strong></p>
<p>   GET /dormReview</p>
<p><strong>Request body</strong></p>
<p>Request body</p>


Parameter | Type | Description
-- | -- | --
DormId | uint64 | dormId


<p><strong>Example</strong></p>
<p>{</p>
<p>UserId: 1,</p>
<p>DormId: 1,</p>
<p>Review: “Quite nice it was a pretty room with a nice review nothing bad about it and overall quite comfortable.”,</p>
<p>CreateAt: 12-12-2023 00:00:00,</p>
<p>RatingPrice: 5,</p>
<p>RatingLocation: 5,</p>
<p>RatingFacility: 4,</p>
<p>RatingSanitary: 4,</p>
<p>RatingSecurity: 5,</p>
<p>RatingOverall: 5</p>
<p>}</p>
<p><strong>fail</strong></p>
<p>400 ( dorm not found )</p>
<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3>post dormReview</h3>
<pre><code>  user post new review of dorm
</code></pre>
<p><strong>URL</strong></p>
<p>POST /postReview</p>
<p><strong>Request body</strong></p>
<p>request body</p>


Parameter | Type | Description
-- | -- | --
UserId | uint64 | userId
DormId | uint64 | dormId
Review | String | review text
RatingPrice | int | rating of price property
RatingLocation | int | rating of dorm-location property
RatingFacility | int | rating of facility property
RatingSanitary | int | rating of sanitary property
RatingSecurity | int | rating of security property
RatingOverall | int | overall rate


<p><strong>Example</strong></p>
<p>{</p>
<p>UserId: 1,</p>
<p>DormId: 1,</p>
<p>Review: “Quite nice it was a pretty room with a nice review nothing bad about it and overall quite comfortable.”,</p>
<p>CreateAt: 12-12-2023 00:00:00,</p>
<p>RatingPrice: 5,</p>
<p>RatingLocation: 5,</p>
<p>RatingFacility: 4,</p>
<p>RatingSanitary: 4,</p>
<p>RatingSecurity: 5,</p>
<p>RatingOverall: 5</p>
<p>}</p>
<p><strong>fail</strong></p>
<p>400 ( create dormReview fail )</p>
<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3>delete dormReview</h3>
<pre><code>  user delete their own review
</code></pre>
<p><strong>URL</strong></p>
<p>DELETE /deleteReview</p>
<p><strong>Request body</strong></p>
<p>Request body</p>


Parameter | Type | Description
-- | -- | --
DormId | uint64 | dormId
UserId | uint64 | UserId


<p><strong>Example</strong></p>
<p>{</p>
<p>DormId: 1,</p>
<p>UserId: 2,</p>
<p>}</p>
<p><strong>fail</strong></p>
<p>400 ( review not found )</p>
<!--EndFragment-->
</body>
</html>