### 도안 모아보기, 케이크 모아보기, 마이페이지 등 탭으로 나눠진 페이지에서 다른 페이지로 이동하면 default 탭으로 탭위치가 초기화되는 문제
- modules 에서 sortType action과 reducer를 새로 만들어서 탭의 state 값을 리덕스로 관리하여 해결완료!

```javascript
// sortType action
const setDesignSortType = createAction(SET_DESIGN_SORTTYPE, (list) => ({
  list,
}));
const setMyDesignSortType = createAction(SET_MYDESIGN_SORTTYPE, (list) => ({
  list,
}));
```

```javascript
// reducer
    [SET_DESIGN_SORTTYPE]: (state, action) =>
      produce(state, (draft) => {
        draft.design_sort_type = action.payload.list;
      }),
    [SET_MYDESIGN_SORTTYPE]: (state, action) =>
      produce(state, (draft) => {
        draft.mydesign_sort_type = action.payload.list;
      }),
```

```javascript
// dispatch action
        <NewButton
          onClick={() => {
            setSortType("createdDate");
            dispatch(designAction.setDesignSortType("createdDate"));
          }}
          sortType={sortType}
        >
          최신순
        </NewButton>

        <LikeButton
          onClick={() => {
            setSortType("likeCnt");
            dispatch(designAction.setDesignSortType("likeCnt"));
          }}
          sortType={sortType}
        >
          좋아요순
        </LikeButton>
        <CommentButton
          onClick={() => {
            setSortType("commentCnt");
            dispatch(designAction.setDesignSortType("commentCnt"));
          }}
          sortType={sortType}
        >
          댓글순
        </CommentButton>
        <CheckButton
          onClick={() => {
            setSortType("viewCnt");
            dispatch(designAction.setDesignSortType("viewCnt"));
          }}
          sortType={sortType}
        >
          조회수순
        </CheckButton>
```