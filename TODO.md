## TODO
1. 정렬 기준 변경 기능
2. 영화 검색 기능
3. 영화 정보 상세 보기
4. DI 적용
5. Pull to refresh
6. 클린 아키텍처 적용

## 생각 중
- 정렬 기준 변경, 검색 등을 사용하면 화면에 나오는 데이터를 통째로 교체해야 한다
    - 데이터를 교체할 때마다 다른 api를 써야하는데 PageKeyedDataSource로 중복코드 없이 어떻게 깔끔하게 처리할 수 있을지 고민
- observe LiveData<PagedList>
    - loadAfter, loadInitial로 새로운 페이지를 가져와도 LiveData<PagedList>의 onChange는 호출되지 않는다. 데이터를 처음 가져오거나 완전히 교체해야만 갱신된다. LiveData<PagedList>에 map으로 다른 LiveData랑 연동하고 싶은데 observing 할 방법은 아직 못찾음