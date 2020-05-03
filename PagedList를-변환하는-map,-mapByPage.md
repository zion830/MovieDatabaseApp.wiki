페이징 라이브러리는 Android Jetpack에서 추가된 라이브러리다. RecyclerView + LiveData랑 같이 사용하면 무한스크롤을 쉽게 구현할 수 있다.
RecyclerView에 들어갈 데이터를 보관하는 LiveData를 만들때 보통은 List를 사용하겠지만, Paging Library를 이용하려면 `PagedList`라는 지정된 콜렉션을 사용해야 한다.

그동안 List&lt;A&gt;를 List&lt;B&gt;로 변형하고 싶다면 kotlin의 map을, LiveData&lt;A&gt;를 LiveData&lt;B&gt;로 변형하고 싶으면 androidx.lifecycle.Transformations의 map을 사용했을 것이다. 마찬가지로 LiveData<PagedList<X>>를 LiveData<PagedList<Y>>로 변형하고 싶을 때가 있는데, 이때는 DataSource.Factory에 정의된 `map()`, `mapByPage()`라는 함수를 사용할 수 있다. 사용 방법은 기존의 map과 동일하고, 차이점은 반환 타입이 List가 아닌 PagedList라는 것이다.

-   map : map 내부에 item 타입으로 X가 넘어옴
-   mapByPage : map 내부에 item 타입으로 List<X>가 넘어옴

PagedList를 생성하기 위해선 다음과 같이 LivePagedListBuilder를 사용해야 한다.

```
private val pageDataSource = MoviePageDataSource.Factory()

val pagingMovieList: LiveData<PagedList<Movie>> =
	LivePagedListBuilder(pageDataSource, MoviePageDataSource.moviePageConfig).build()
```

만약 PagedList<Movie>를 PagedList<MovieUiModel>로 변환하고 싶으면 다음과 같이 DataSource 객체에 map이나 mapByPage를 적용하면 된다.

```
private val pageDataSource = MoviePageDataSource.Factory().map<MovieUiModel> { 
    // 각각의 item이 로딩될 때 호출되는 부분으로, 새로운 type을 반환하도록 코드 작성
    return@map it.toUiModel() 
}

val pagingMovieList: LiveData<PagedList<MovieUiModel>> =
	LivePagedListBuilder(pageDataSource, MoviePageDataSource.moviePageConfig).build()
```

참고
- [PagedList](https://developer.android.com/reference/androidx/paging/PagedList)