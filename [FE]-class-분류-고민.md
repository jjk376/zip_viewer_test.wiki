![첫화면](https://github.com/jjk376/zip_viewer_test/blob/study/%EC%82%BD%EC%A7%88/%EC%B2%AB%20%ED%99%94%EB%A9%B4.PNG)
# file Drop Handler
 - drop 이벤트가 upload Access 모델과 연결됨.

# upload Access 모델(??)
 - upload할 파일을 관리함.
 - upload 진행 상황이 upload Item view로 연결됨.
 - 다만 업로드 완료된 상황을 file list 모델에게도 알려줘야함.

# file list 모델
 - upload된 파일을 관리함.
 - upload가 완료 되면 file list 모델에 추가됨.
 - file list 모델이 file List View에 반영됨.

# upload Item List View
 - 파일 하나당 업로드 완료결과/진행과정 등을 보여줌.

# file List View
 - 사용자가 올렸던 파일들을 보여줌
 - 여기서 압축파일 viewer로 넘어갈 수 있다.