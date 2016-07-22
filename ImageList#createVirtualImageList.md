# about

フィルター処理により生成されるImageList型のインスタンスに、生成元のImageListから画像リストを取出し、
あたかも生成されたImageListはファイルからのフィルター処理された画像リストとみなされるようにする。


# detail

## @images

配列


```rb
destImage = ImageList.new ''
destImage.setParentImages(@images)
destImage.setParentOrientation(@image)
destImage
```

# ImageList#setParentImages

