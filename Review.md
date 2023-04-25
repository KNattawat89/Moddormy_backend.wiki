<html>
<body>
<h2>For review feature</h2>
<h3>get dormReview</h3>
  <p>get user’s review to show all reviews of each dorm </p>

<p><strong>URL</strong></p>
<p><code>GET /dormReview</code></p>
<p><strong>Request body</strong></p>
<p>Request body</p>


Parameter | Type | Description
-- | -- | --
DormId | uint64 | dormId

<html>
<body>
<p><strong>Success</strong></p>
<p>Response</p>


Parameter | Type | Description
-- | -- | --
UserId | uint64 | userId
DormId | uint64 | dormId
Review | String | review text
CreateAt | Datetime | created date of each review
RatingPrice | int | rating of price property
RatingLocation | int | rating of dorm-location property
RatingFacility | int | rating of facility property
RatingSanitary | int | rating of sanitary property
RatingSecurity | int | rating of security property
RatingOverall | int | overall rate

**Example**
```
{ 
	UserId: 1,
	DormId: 1,
	Review: “Quite nice it was a pretty room with a nice review nothing bad about it and overall quite comfortable.”,
	CreateAt: 12-12-2023 00:00:00,
	RatingPrice: 5,
	RatingLocation: 5,
	RatingFacility: 4,
	RatingSanitary: 4,
	RatingSecurity: 5,
	RatingOverall: 5
}
```
<!--EndFragment-->
</body>
</html>

<p><strong>fail</strong></p>
<p>400 ( dorm not found )</p>

</body>
</html>

---
<html>
<body>
<h3>post dormReview</h3>
<p>  user post new review of dorm </p>

<p><strong>URL</strong></p>
<p><code>POST /postReview</code></p>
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
<pre><code>
{ 
	UserId: 1,
	DormId: 1,
	Review: “Quite nice it was a pretty room with a nice review nothing bad about it and overall quite comfortable.”,
	CreateAt: 12-12-2023 00:00:00,
	RatingPrice: 5,
	RatingLocation: 5,
	RatingFacility: 4,
	RatingSanitary: 4,
	RatingSecurity: 5,
	RatingOverall: 5
}

</code></pre>

<html>
<body>
<p><strong>Success</strong></p>
<p>Response</p>


Parameter | Type | Description
-- | -- | --
UserId | uint64 | userId
DormId | uint64 | dormId
Review | String | review text
CreateAt | Datetime | created date of each review
RatingPrice | int | rating of price property
RatingLocation | int | rating of dorm-location property
RatingFacility | int | rating of facility property
RatingSanitary | int | rating of sanitary property
RatingSecurity | int | rating of security property
RatingOverall | int | overall rate


<p><strong>Example</strong></p>
<pre><code>{ 
	UserId: 1,
	DormId: 1,
	Review: “Quite nice it was a pretty room with a nice review nothing bad about it and overall quite comfortable.”,
	CreateAt: 12-12-2023 00:00:00,
	RatingPrice: 5,
	RatingLocation: 5,
	RatingFacility: 4,
	RatingSanitary: 4,
	RatingSecurity: 5,
	RatingOverall: 5
}
</code></pre>
<p><strong>fail</strong></p>
<p>400 ( create dormReview fail )</p>
<!--EndFragment-->
</body>
</html>
<p><strong>fail</strong></p>
<p>400 ( create dormReview fail )</p>

</body>
</html>
---
<html>
<body>
<h3>delete dormReview</h3>
<p>  user delete their own review
</p>
<p><strong>URL</strong></p>
<p><code>DELETE /deleteReview</code></p>
<p><strong>Request body</strong></p>
<p>Request body</p>


Parameter | Type | Description
-- | -- | --
DormId | uint64 | dormId
UserId | uint64 | UserId


<p><strong>Example</strong></p>
<html>
<body>
<pre><code>{
	DormId: 1,
	UserId: 2,
}
</code></pre>
<p><strong>Success</strong></p>
<p>Response</p>


Parameter | Type | Description
-- | -- | --
DormId | uint64 | dormId
UserId | uint64 | UserId


**Example**

```
{
	DormId: 1,
	UserId: 2,
}
```

**fail**

400 ( review not found )
</body>
</html>
</body>
</html>