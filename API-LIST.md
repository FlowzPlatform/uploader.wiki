 ***Uploader API List***

-   **Uploader**

    GET <https://api.flowzdigital.com/uploader/uploader>

    POST <https://api.flowzdigital.com/uploader/uploader>
    {"key":"pdm\_uploader","masterJobStatus":"rejected","stepStatus":"upload\_pending","subscriptionId":"ff45ec86-911b-42a3-b073-a50c25c08537","uploadType":"replace"}

    PATCH <https://api.flowzdigital.com/uploader/uploader>[/](https://api.flowzdigital.com/uploader/uploader/:importTrackerId)[:importTrackerId](https://api.flowzdigital.com/uploader/uploader/:importTrackerId)

    For eg - <https://api.flowzdigital.com/uploader/uploader>[/](https://api.flowzdigital.com/uploader/uploader/:importTrackerId) 3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a

    -   If the user is rejecting the job from the dashboard
        { 'masterJobStatus': 'rejected'}

    -   If the user is aborting the import
        { 'stepStatus' : 'validation\_completed', 'totalProduct' : 0, 'uploadProduct' : 0, abort': true }

    -   When validation starts
        { 'stepStatus': 'validation\_running' }

    -   When validation gets completed
        { stepStatus: 'validation\_completed' }

    -   When a file gets uploaded ( suppose Product Price file)
        {"ProductPrice":{"id":"e9afaa14-6d7e-4cf1-889f-1c2b15272bdb","schemaId":"3cddfb44-6b3d-4917-a645-6420d0f22e14", "totalNoOfRecords": 99, "uploadStatus":"completed", "validateStatus":"pending"}}

    PUT <https://api.flowzdigital.com/uploader/uploader>[/:](https://api.flowzdigital.com/uploader/uploader/:importTrackerId)[importTrackerId](https://api.flowzdigital.com/uploader/uploader/:importTrackerId)

    For eg - <https://api.flowzdigital.com/uploader/uploader>[/](https://api.flowzdigital.com/uploader/uploader/:importTrackerId) 3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a

    -   When delete a uploaded file

        {"id":"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a","key":"pdm\_uploader","masterJobStatus":"running","stepStatus":"upload\_pending","subscriptionId":"ff45ec86-911b-42a3-b073-a50c25c08537","uploadType":"replace","user\_id":"5a9fb7fb4135780015eb13d8","username": ”<webmaster1@gmail.com>”}

     -   When abort from server side validation

         Existing obj = {"ProductInformation":{"currentRuleIndex":19,"id":"ea900959-a9e5-4fbc-8849-f04d67d02c98","ruleIndex":19,"schema\_id":"","totalNoOfRecords":9,"uploadStatus":"completed","uploadedAt":"2018-03-08T07:11:36.372Z","validateStatus":"completed"},"createdAt":"2018-03-08T06:59:11.451Z","id":"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a","key":"pdm\_uploader","masterJobStatus":"running","stepStatus":"validation\_running","subscriptionId":"ff45ec86-911b-42a3-b073-a50c25c08537","uploadType":"replace","user\_id":"5a9fb7fb4135780015eb13d8","username":<webmaster1@gmail.com>}

         New obj = {"ProductInformation":{"id":"ea900959-a9e5-4fbc-8849-f04d67d02c98","schema\_id":"","totalNoOfRecords":9,"uploadStatus":"completed","uploadedAt":"2018-03-08T07:11:36.372Z","validateStatus":"pending"},"createdAt":"2018-03-08T06:59:11.451Z","id":"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a","key":"pdm\_uploader","masterJobStatus":"running","stepStatus":"upload\_pending","subscriptionId":"ff45ec86-911b-42a3-b073-a50c25c08537","uploadType":"replace","user\_id":"5a9fb7fb4135780015eb13d8","username":<webmaster1@gmail.com>}

    -   When abort from import step

        Existing obj = {"ProductInformation":{"currentRuleIndex":19,"id":"ea900959-a9e5-4fbc-8849-f04d67d02c98","ruleIndex":19,"schema\_id":"","totalNoOfRecords":9,"uploadStatus":"completed","uploadedAt":"2018-03-08T07:11:36.372Z","validateStatus":"completed"},"createdAt":"2018-03-08T06:59:11.451Z","id":"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a","key":"pdm\_uploader","masterJobStatus":"running","stepStatus":"validation\_completed","subscriptionId":"ff45ec86-911b-42a3-b073-a50c25c08537","uploadType":"replace","user\_id":"5a9fb7fb4135780015eb13d8","username":<webmaster1@gmail.com>}

        New obj = {"ProductInformation":{"id":"ea900959-a9e5-4fbc-8849-f04d67d02c98","schema\_id":"","totalNoOfRecords":9,"uploadStatus":"completed","uploadedAt":"2018-03-08T07:11:36.372Z","validateStatus":"pending"},"createdAt":"2018-03-08T06:59:11.451Z","id":"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a","key":"pdm\_uploader","masterJobStatus":"running","stepStatus":"upload\_pending","subscriptionId":"ff45ec86-911b-42a3-b073-a50c25c08537","uploadType":"replace","user\_id":"5a9fb7fb4135780015eb13d8","username":<webmaster1@gmail.com>}

-   **Uploader-schema**

    GET [https://api.flowzdigital.com/uploader/uploader-](https://api.flowzdigital.com/uploader/uploader-schema)[schema](https://api.flowzdigital.com/uploader/uploader-schema)

    POST [https://api.flowzdigital.com/uploader/uploader-](https://api.flowzdigital.com/uploader/uploader-schema)[schema](https://api.flowzdigital.com/uploader/uploader-schema)

    {"import\_tracker\_id":"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a","name":"Product Info",
    "schema":{"\_id":{"allowedValues": \[ \],"defaultValue":"","label":"\_id","maxLength":"","optional":true,"regEx":"","type":"string"},"attr \_colors":{"allowedValues": \[ \],"defaultValue":"","label":"Attribute Color","maxLength":"","optional":false,"regEx":"","type":"string"}},

<!-- -->

-   **Uploader-csv-file-mapping**

    GET [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/uploader-csv-file-mapping)[uploader-csv-file-mapping](https://api.flowzdigital.com/uploader/uploader-csv-file-mapping)

    POST [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/uploader-csv-file-mapping)[uploader-csv-file-mapping](https://api.flowzdigital.com/uploader/uploader-csv-file-mapping)

    {"fileTypeId":"Product Info","import\_tracker\_id":"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a","mapping":\[{"csvHeader":"product\_id","schemaObj":{"allowedValues":\[\],"defaultValue":"","label":"Product Id","maxLength":"","optional":true,"regEx":"","type":"string"},"sysHeader":"product\_id","transform":"","transformMethod":""},{"csvHeader":"sku","schemaObj":{"allowedValues":\[\],"defaultValue":"","label":"SKU","maxLength":"","optional":false,"regEx":"","type":"string"},"sysHeader":"sku","transform":"","transformMethod":""}\],"subscriptionId": "ff45ec86-911b-42a3-b073-a50c25c08537","username": "webmaster1@gmail.com"}

<!-- -->

-   **Uploader-csv-files**

    GET [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/uploader-csv-files)[uploader-csv-files](https://api.flowzdigital.com/uploader/uploader-csv-files)

    POST [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/uploader-csv-files)[uploader-csv-files](https://api.flowzdigital.com/uploader/uploader-csv-files)

    {"import\_tracker\_id":"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a","name":"information (copy).csv","size":18577,"subscriptionId":"ff45ec86-911b-42a3-b073-a50c25c08537","username": webmaster1@gmail.com}

-   **Import-to-jobqueue**

    POST [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/import-tojobqueue)[import-to-jobqueue](https://api.flowzdigital.com/uploader/import-tojobqueue)

    {"importTrackerId":"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a"}

-   **Import-to-confirm**

    POST [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/import-to-confirm)[import-to-confirm](https://api.flowzdigital.com/uploader/import-to-confirm)

    {"importTrackerId":"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a"}

-   **Pdm-uploader-data**

    -   This is a socket service

    { 'activetab': ‘Product Information’, 'newCSV': { "\_id" : "3acb7ec0-5738-11e8-893f-cf68a185b78e", "product\_id" : "13194", "sku" : "EDFT", "country" : "US", "available\_currencies" : "USD|CAD|AUD", "available\_regions" : "US,AU", "nonavailable\_regions" : "", "price\_1" : 1.5 , "username" : "webmaster1@gmail.com","import-tracker\_id" : "3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a","fileID" : "057dfd28-31c5-49dd-b825-7dfea95d74ec"}}

    -   To delete all the records

        DELETE [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId)[pdm-uploader-data/:importTrackerId](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId)[? ](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId?sheet_name=name)[sheet\_name=name](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId?sheet_name=name)

        For eg : DELETE [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId)[pdm-uploader-data/](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId) 3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a?sheet\_name=Product Information

    -   To delete selected records

        DELETE [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId)[pdm-uploader-data/:importTrackerId](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId)[? ](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId?sheet_name=name)[sheet\_name=name](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId?sheet_name=name)&deletedIds=ids\_array

        For eg : DELETE [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId)[pdm-uploader-data/](https://api.flowzdigital.com/uploader/pdm-uploader-data/:importTrackerId) 3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a?sheet\_name=Product Information&deletedIds=\[3acb7ec0-5738-11e8-893f-cf68a185b78e\]

<!-- -->

-   **Uploader-validation**

    -   This service is used to validate the data

        POST [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/uploader-validation)[uploader-validation](https://api.flowzdigital.com/uploader/uploader-validation)

        { id:"3729c5dc-495c-4d0d-ad38-d0d9b1a74a2a", key:"ProductPrice", sheet\_name:"Product Price", username:webmaster1@gmail.com}

        PATCH [https://api.flowzdigital.com/uploader/](https://api.flowzdigital.com/uploader/uploader-validation)[uploader-validation](https://api.flowzdigital.com/uploader/uploader-validation)

        { columnname : "qty\_1\_max", newValue : "9999", row : 0 , sheet\_name : "Product Price", \_id : "1f672410-5a65-11e8-ae58-d73c581c2923"}

