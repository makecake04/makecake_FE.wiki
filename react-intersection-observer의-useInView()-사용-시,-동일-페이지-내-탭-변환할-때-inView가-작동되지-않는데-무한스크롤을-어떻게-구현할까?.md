### mapping 되는 배열 중에 가장 마지막 요소에만 ref를 걸어줌</br>
➤ 완벽하게 해결되지 않음

```javascript
likeStore.map((v, idx) => {
              return (
                <OneStore
                  key={idx}
                  ref={likeStore.length === idx + 1 ? refStore : null}
                  onClick={() => {
                    navigate(`/storedetail/${v.storeId}`);
                  }}
                >
```
### 탭 마다 inView를 나눠서 진행하여 해결완료!

```javascript
  useEffect(() => {
    if (toggleState === 1) {
      dispatch(storeAction.getLikeStoreDB(pageNumber));
    } else if (toggleState === 2) {
      dispatch(storeAction.getMyReviewDB(pageNumber));
    }
  }, [pageNumber, toggleState]);

  useEffect(() => {
    if (inViewStore) {
      setPageNumber(pageNumber + 1);
    } else if (inViewReview) {
      setPageNumber(pageNumber + 1);
    }
  }, [inViewStore, inViewReview]);
```