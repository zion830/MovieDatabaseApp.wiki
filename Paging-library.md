### Paging library 나오기 전에 쓰이던 API
- CursorAdapter는 데이터베이스의 쿼리결과를 ListView의 항목들에 쉽게 매핑시켜주었지만, 데이터베이스 쿼리를 UI 스레드에서 하는것과 Cursor를 이용하기 때문에 데이터의 페이징을 비효율적으로 하는 단점이었다. 더 많은 정보를 확인하려면 Large Database Queries on Android 블로그 글을 확인한다.
- AsyncListUtil은 RecyclerView에서 포지션 기반의 페이징을 허용하지만, 포지션 기반이 아닌 페이징은 허용하지 않는다. 또한, 셀수 있는 데이터셋에서 null을 플레이스 홀더로 강제로 사용한다.

출처: https://wsym.tistory.com/entry/paging-Library-pagedList-pagedListAdapter

### 주요 구성 요소
- [PagedList](https://developer.android.com/topic/libraries/architecture/paging/) : chunk 또는 페이지 단위로 데이터를 로드한다. 새로운 데이터가 추가되면 기존의 PagedList 객체에 삽입됨.
- DataSource : 서버 or 데이터베이스로부터 PagedList에 필요한 데이터를 제공하는 역할
    - PositionalDataSoure : position 기반으로 임의의 위치에서 원하는 사이즈만큼의 데이터 로드. 전체 갯수가 고정된 데이터 집합을 페이징할 때 적합.
    - ItemKeyedDataSource : key 기반(이전 데이터의 타임스탬프 등 특정 요소)으로 데이터를 로드
    - PageKeyedDataSource : 페이지 번호 기반으로 데이터를 로드

### 로드 방식
1) 모든 데이터 리스트를 한 번에 메모리에 적재하지 않음. 현재 RecyclerView에 표시할 N개의 항목만 메모리에 할당하고, 나머지는 null.
2) 사용자가 스크롤을 해 null인 요소에 접근
3) PagedList는 해당 요소가 속한 청크를 DataSource에 요청
4) PagedList는 데이터가 로드될 때까지 그 데이터를 null로 표시함
5) 데이터 로드가 완료되면 PagedListAdpater의 onBindViewHolder 함수가 자동으로 호출되면서 뷰를 구성하는 형태
```kotlin
class ConcertAdapter() : PagedListAdapter<Concert, ConcertViewHolder>(DIFF_CALLBACK) {
        fun onBindViewHolder(holder: ConcertViewHolder, position: Int) {
            val concert: Concert? = getItem(position)

            // Note that "concert" is a placeholder if it's null.
            holder.bindTo(concert)
        }

        companion object {
            private val DIFF_CALLBACK = object :
                    DiffUtil.ItemCallback<Concert>() {
                // Concert details may have changed if reloaded from the database,
                // but ID is fixed.
                override fun areItemsTheSame(oldConcert: Concert,
                        newConcert: Concert) = oldConcert.id == newConcert.id

                override fun areContentsTheSame(oldConcert: Concert,
                        newConcert: Concert) = oldConcert == newConcert
            }
        }
    }
```

### 사용해서 편리한 점
- 백그라운드에서 diffing 처리 알아서 해줌
- 다음 데이터가 로드되는 타이밍(스크롤 위치) 체크할 필요 없음
### 불편한 점
- `loadAfter()` 요거 외로 아이템을 직접 수정, 삭제, 추가할 수가 없음

> 참고: PagedList의 콘텐츠는 변경할 수 없습니다. 즉, 새 콘텐츠를 PagedList 인스턴스에 로드할 수 있지만 로드한 후에는 로드된 항목 자체를 변경할 수 없습니다. 따라서 PagedList의 콘텐츠가 업데이트되면 PagedListAdapter 개체는 업데이트된 정보가 포함된 완전히 새로운 PagedList를 받습니다.