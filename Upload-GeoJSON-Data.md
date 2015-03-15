## [Home](https://github.com/melvrickgoh/is415/wiki/)
## Upload Flowthrough: Geojson Polygon Data

1. Client: Upload to server
    1. Attributes to specify
        1. Layer title (layerTitle)
        1. Layer filename (layerFileName)
        1. Layer type (layerType - polygon, point)
1. Server: action upon recieving
    1. Store on filesystem temporarily
    2. Generate uuid
    3. Store file on s3 (named as uuid + ".json"). Public URL given as endpoint. Returns a json object called url
```
    //on err: callback(false,package);
    //{
		error: true,
		err: errStack,
		rawContent: fileData
      }
    //on success: callback(true,package);
    //{
		success: true,
		url: publicEndpoint,
		layerTitle: fileData.layerTitle,
		layerType: fileData.layerType,
		rawContent: fileData
	}
    //data input supplied
    //{
		layerFileName
		layerTitle
		layerType: 'polygon'
      }
    //method to call
    GeoUploadController.uploadToS3(fileData,userGoogleID,callback)
    //
```

    4. Save to database backend as filerecord. Following attributes are to be stored:

```
    // Controller for handling upload of file to S3 (includes updating the S3 tracking DB)
    GeoUploadController.uploadToS3(fileData,userGoogleID,callback);

    // fileData supplied comes in the following format and must contain the following information
    {
        layerTitle
        layerFileName
        layerType
    }
```
1. Client: Receives endpoint containing the following
```
    {
        success: true,
        url: <url of the geojson file,
        layerTitle: <title of layer as supplied just now>
        layerType: <type of layer as supplied just now>
        rawContent: fileData
    }
```
1. Client: use this endpoint to now load your data, it will be passed as a json that is now stored on AWS S3