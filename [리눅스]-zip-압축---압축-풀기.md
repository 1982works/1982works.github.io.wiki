## 압축(현재 폴더만)
    $ zip test.zip ./*

## 압축(현재 폴더 하위 폴더 포함)
    $ zip -r test.zip ./*

## 압축 풀기
    $ unzip test.zip -d ./target

## 분할 압축
    $ zip -s 300 test.zip *

## 분할 압축 풀기
    $ cat test.z01 test.zip > test-concat.zip
    $ zip -F test-concat.zip
    $ unzip test-concat.zip
