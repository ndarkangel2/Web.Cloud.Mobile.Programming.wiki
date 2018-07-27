### LAB 4 REPORT
## Creating Android Applications with this features:

1. Storage:

Use either firebase or open SQLite or file storage

 2.Service:

Use either Location or Sensors or Media etc...

3.API:

Use any of the Machine Learning/ Social Media related API(Except the one used in Lab3)

4.Layout:

Grid Layout5.UI/UX DesignThe app should have a good UI/UX

## Application Name:
## Budget Application
# 1. Storage:

I create the application that records daily expense to use this application I had to use database helper 
This is the code:
```
public class DataBaseHelper extends SQLiteOpenHelper {
    public static final String DATABASE_NAME = "MyBudget.db";
    public static final String EXPENSE_TABLE_NAME = "Category";
    public static final String EXPENSE_COLUMN_CATEGORY_NAME = "NAME";
    public static final String EXPENSE_ADD_COLUMN_AMOUNT = "AMOUNT";
    public DataBaseHelper(Context context) {
        super(context, DATABASE_NAME, null, 1);
    }
    @Override
    public void onCreate(SQLiteDatabase db) {
        String createTable = "create table " + EXPENSE_TABLE_NAME + " (ID INTEGER PRIMARY KEY AUTOINCREMENT, NAME TEXT, AMOUNT TEXT)";
        db.execSQL(createTable);
    }
    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        onCreate(db);
    }
    public boolean insertCategory(String category_name, String amount) {
        SQLiteDatabase db = this.getWritableDatabase();
        ContentValues values = new ContentValues();
        values.put(EXPENSE_COLUMN_CATEGORY_NAME, category_name);//column name, column value
        values.put(EXPENSE_ADD_COLUMN_AMOUNT, amount);
        // Inserting Row
        long result = db.insert(EXPENSE_TABLE_NAME, null, values);//tableName, nullColumnHack, ContentValues
        assert (result < -1) : "Result is " + result;
        if (result == -1) return false;
        else return true;
    }
    public Cursor getData() {
        SQLiteDatabase db = this.getReadableDatabase();
        Cursor res = db.rawQuery("select * from " + EXPENSE_TABLE_NAME, null);
        return res;
    }
    public Cursor getSum() {
        SQLiteDatabase db = this.getWritableDatabase();
        Cursor cursor_EA = db.rawQuery("select NAME , sum(AMOUNT) As Total from Category group by NAME ", null);
        return cursor_EA;
    }
    public Cursor Cleardb() {
        SQLiteDatabase db = this.getWritableDatabase();
        Cursor cursor_DT = db.rawQuery("Delete from " + EXPENSE_TABLE_NAME, null);
        return cursor_DT;
    }
}
```
This is the code we use to insert data to database using data helper 
```
enter.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        boolean isInserted =  myDatabase.insertCategory( myspinner.getSelectedItem().toString(), amound.getText().toString() );
        if(isInserted = true)
            Toast.makeText(Budget.this, "Data Inserted", Toast.LENGTH_LONG).show();
        else
            Toast.makeText(Budget.this, "Data not Inserted", Toast.LENGTH_LONG).show();
    }
});
```
You can see I can enter price for the food 

 
![](https://github.com/ndarkangel2/Web.Cloud.Mobile.Programming/blob/master/Source/Lab4/pictures/1.png)


Then I can see if the data can have inserted to database


 
![](https://github.com/ndarkangel2/Web.Cloud.Mobile.Programming/blob/master/Source/Lab4/pictures/2.png)


We can add $10 more to Food and see how much total I spend to food, all I have to do is click on view total


 


![](https://github.com/ndarkangel2/Web.Cloud.Mobile.Programming/blob/master/Source/Lab4/pictures/3.png)


You can see the result is $14 for the food now
# 2.Service:

For the service I add camera because user can store their purchase recite 
This is the code: 
```
public class Camera extends AppCompatActivity {
    int TAKE_PHOTO_CODE = 0;
    ImageView userImage ;
    private static final int MY_CAMERA_REQUEST_CODE = 100;
    @RequiresApi(api = Build.VERSION_CODES.M)
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_camera);
        userImage = (ImageView) findViewById(R.id.view_photo);
        //Button click eventlistener. Initializes the camera.
        Toast.makeText(this,"In camera activity",Toast.LENGTH_SHORT).show();
        if (checkSelfPermission(Manifest.permission.CAMERA) != PackageManager.PERMISSION_GRANTED) {
            requestPermissions(new String[]{Manifest.permission.CAMERA}, MY_CAMERA_REQUEST_CODE);
        }
    }
    public void callCamera(View v) {
        //Toast.makeText(getApplicationContext(),"on take photo click",Toast.LENGTH_SHORT).show();
        Intent cameraIntent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
        if (cameraIntent.resolveActivity(getPackageManager()) != null) {
            startActivityForResult(cameraIntent, TAKE_PHOTO_CODE);
        }
    }
    //If the photo is captured then set the image view to the photo captured.
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == TAKE_PHOTO_CODE && resultCode == RESULT_OK) {
            Bitmap photo = (Bitmap) data.getExtras().get("data");
            userImage.setImageBitmap(photo);
            Log.d("CameraDemo", "Pic saved");
        }
    }
    }
```
This is the result from the code: 


![](https://github.com/ndarkangel2/Web.Cloud.Mobile.Programming/blob/master/Source/Lab4/pictures/4.png)





 


When user click on the take photo, this is the result:


 


![](https://github.com/ndarkangel2/Web.Cloud.Mobile.Programming/blob/master/Source/Lab4/pictures/5.png)

# 3.API:

For the Machine Learning/ Application Programming Interface I used item recognition and Calendar 
I can’t include all the codes for the item recognition because of this reason I just post main part of item recognition 
```
public class Recognize extends AppCompatActivity {

    private static final String STATE_IMAGE = "image";
    private static final int REQUEST_CAMERA = 1;
    private static final int REQUEST_GALLERY = 2;

    // Visual Recognition Service has a maximum file size limit that we control by limiting the size of the image.
    private static final float MAX_IMAGE_DIMENSION = 1200;

    private VisualRecognition visualService;
    private RecognitionResultFragment resultFragment;

    private String mSelectedImageUri = null;
    private File output = null;

    @Override
    protected void onCreate(final Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_recognize);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);

        // Set and create temp storage for camera to utilize when taking a picture
        if (savedInstanceState == null) {
            File dir = getExternalFilesDir(Environment.DIRECTORY_DCIM);
            dir.mkdirs();
            output = new File(dir, "mCameraContent.jpeg");
        } else {
            output = (File)savedInstanceState.getSerializable("com.ibm.visual_recognition.EXTRA_FILENAME");
        }

        // Using a retained fragment to hold our result from the Recognition Service, create if it doesn't exist.
        resultFragment = (RecognitionResultFragment)getSupportFragmentManager().findFragmentByTag("result");
        if (resultFragment == null) {
            resultFragment = new RecognitionResultFragment();
            resultFragment.setRetainInstance(true);
            getSupportFragmentManager().beginTransaction().add(R.id.fragment_container, resultFragment, "result").commit();
        }

        // While the fragment retains the result from Recognition, we need to handle the selected image ourselves.
        if (savedInstanceState != null) {
            mSelectedImageUri = savedInstanceState.getString(STATE_IMAGE);
            Toast.makeText(this, mSelectedImageUri.toString(), Toast.LENGTH_LONG).show();
            // Re-fetch the selected Bitmap from its Uri, or if null, restore the default image.
            if (mSelectedImageUri != null) {
                Uri imageUri = Uri.parse(mSelectedImageUri);
                Bitmap selectedImage = fetchBitmapFromUri(imageUri);

                ImageView selectedImageView = (ImageView) findViewById(R.id.selectedImageView);
                selectedImageView.setImageBitmap(selectedImage);
            } else {
                ImageView selectedImageView = (ImageView) findViewById(R.id.selectedImageView);
                selectedImageView.setImageDrawable(ContextCompat.getDrawable(this, R.mipmap.bend));
            }
        }

        ImageButton cameraButton = (ImageButton) findViewById(R.id.cameraButton);
        cameraButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent cameraIntent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
                if(output == null){
                    output=(File)savedInstanceState.getSerializable("com.ibm.visual_recognition.EXTRA_FILENAME");
                }
                cameraIntent.putExtra(MediaStore.EXTRA_OUTPUT, Uri.fromFile(output));
                startActivityForResult(cameraIntent, REQUEST_CAMERA);
            }
        });

        ImageButton galleryButton = (ImageButton) findViewById(R.id.galleryButton);
        galleryButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent galleryIntent = new Intent(Intent.ACTION_PICK, android.provider.MediaStore.Images.Media.EXTERNAL_CONTENT_URI);
                startActivityForResult(galleryIntent, REQUEST_GALLERY);
            }
        });

        // Core SDK must be initialized to interact with Bluemix Mobile services.
        BMSClient.getInstance().initialize(getApplicationContext(), BMSClient.REGION_US_SOUTH);
        IamOptions.Builder iamOptionsBuilder =new IamOptions.Builder();
        iamOptionsBuilder.apiKey(getString(R.string.visualrecognitionApikey));

        visualService = new VisualRecognition("2018-03-19",
                iamOptionsBuilder.build());

        // Immediately on start attempt to validate the user's credentials from credentials.xml.
        ValidateCredentialsTask vct = new ValidateCredentialsTask();
        vct.execute();
    }

    @Override
    public void onResume() {
        super.onResume();



    }

    @Override
    public void onPause() {
        super.onPause();

    }

    @Override
    public void onDestroy() {
        // Have the fragment save its state for recreation on orientation changes.
        resultFragment.saveData();
        super.onDestroy();
    }

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        // Inflate the menu; this adds items to the action bar if it is present.
        getMenuInflater().inflate(R.menu.menu_main, menu);
        return true;
    }

    @Override
    protected void onSaveInstanceState(Bundle savedInstanceState) {
        // Save the URI of the currently selected image for recreation.
        savedInstanceState.putString(STATE_IMAGE, mSelectedImageUri);

        super.onSaveInstanceState(savedInstanceState);
    }

    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (resultCode == Activity.RESULT_OK) {
            if (requestCode == REQUEST_GALLERY || requestCode == REQUEST_CAMERA) {
                Uri uri = null;

                // Create uri from temp storage if returned intent could not gather Uri
                if (uri == null) {
                    uri = Uri.fromFile(output);
                }

                mSelectedImageUri = uri.toString();

                // Fetch the Bitmap from the Uri.
                Bitmap selectedImage = fetchBitmapFromUri(uri);

                // Set the UI's Bitmap with the full-sized, rotated Bitmap.
                ImageView resultImage = (ImageView) findViewById(R.id.selectedImageView);
                resultImage.setImageBitmap(selectedImage);

                // Resize the Bitmap to constrain within Watson Image Recognition's Size Limit.
                selectedImage = resizeBitmapForWatson(selectedImage, MAX_IMAGE_DIMENSION);

                // Send the resized, rotated, bitmap to the Classify Task for Classification.
                ClassifyTask ct = new ClassifyTask();
                ct.execute(selectedImage);
            }
        }
    }

    /**
     * Displays an AlertDialogFragment with the given parameters.
     * @param errorTitle Error Title from values/strings.xml.
     * @param errorMessage Error Message either from values/strings.xml or response from server.
     * @param canContinue Whether the application can continue without needing to be rebuilt.
     */
    private void showDialog(int errorTitle, String errorMessage, boolean canContinue) {
        DialogFragment newFragment = AlertDialogFragment.newInstance(errorTitle, errorMessage, canContinue);
        newFragment.show(getFragmentManager(), "dialog");
    }

    /**
     * Asynchronously contacts the Visual Recognition Service to see if provided Credentials are valid.
     */
    private class ValidateCredentialsTask extends AsyncTask<Void, Void, Void> {

        @Override
        protected Void doInBackground(Void... params) {
            // Check to see if the user's credentials are valid or not along with other errors.
            try {
                visualService.listClassifiers().execute();
            } catch (Exception ex) {
                if (ex.getClass().equals(ForbiddenException.class) ||
                        ex.getClass().equals(IllegalArgumentException.class)) {
                    showDialog(R.string.error_title_invalid_credentials,
                            getString(R.string.error_message_invalid_credentials), false);
                }
                else if (ex.getCause() != null && ex.getCause().getClass().equals(UnknownHostException.class)) {
                    showDialog(R.string.error_title_bluemix_connection,
                            getString(R.string.error_message_bluemix_connection), true);
                }
                else {
                    showDialog(R.string.error_title_default, ex.getMessage(), true);
                    ex.printStackTrace();
                }
            }
            return null;
        }
    }

    /**
     * Asynchronously sends the selected image to Visual Recognition for Classification then passes the
     * result to our RecognitionResultBuilder to display to the user.
     */
    private class ClassifyTask extends AsyncTask<Bitmap, Void, ClassifyTaskResult> {

        @Override
        protected void onPreExecute() {
            ProgressBar progressSpinner = (ProgressBar)findViewById(R.id.loadingSpinner);
            progressSpinner.setVisibility(View.VISIBLE);

            // Clear the current image tags from our result layout.
            LinearLayout resultLayout = (LinearLayout) findViewById(R.id.recognitionResultLayout);
            resultLayout.removeAllViews();
        }

        @Override
        protected ClassifyTaskResult doInBackground(Bitmap... params) {
            Bitmap createdPhoto = params[0];

            // Reformat Bitmap into a .jpg and save as file to input to Watson.
            ByteArrayOutputStream bytes = new ByteArrayOutputStream();
            createdPhoto.compress(Bitmap.CompressFormat.JPEG, 100, bytes);

            try {
                File tempPhoto = File.createTempFile("photo", ".jpg", getCacheDir());
                FileOutputStream out = new FileOutputStream(tempPhoto);
                out.write(bytes.toByteArray());
                out.close();

                // Two different service calls for objects and for faces.
                ClassifyOptions classifyImagesOptions = new ClassifyOptions.Builder().imagesFile(tempPhoto).build();
                DetectFacesOptions detectFacesOptions = new DetectFacesOptions.Builder().imagesFile(tempPhoto).build();

                ClassifiedImages classification = visualService.classify(classifyImagesOptions).execute();
                DetectedFaces faces = visualService.detectFaces(detectFacesOptions).execute();

                ClassifyTaskResult result = new ClassifyTaskResult(classification, faces);

                tempPhoto.delete();

                return result;
            } catch (Exception ex) {
                if (ex.getCause() != null && ex.getCause().getClass().equals(UnknownHostException.class)) {
                    showDialog(R.string.error_title_bluemix_connection,
                            getString(R.string.error_message_bluemix_connection), true);
                } else {
                    showDialog(R.string.error_title_default, ex.getMessage(), true);
                    ex.printStackTrace();
                }
                return null;
            }
        }

        @Override
        protected void onPostExecute(ClassifyTaskResult result) {
            ProgressBar progressSpinner = (ProgressBar)findViewById(R.id.loadingSpinner);
            progressSpinner.setVisibility(View.GONE);

            if (result != null) {
                // If not null send the full result from ToneAnalyzer to our UI Builder class.
                RecognitionResultBuilder resultBuilder = new RecognitionResultBuilder(Recognize.this);
                LinearLayout resultLayout = (LinearLayout) findViewById(R.id.recognitionResultLayout);

                if(resultLayout != null){
                    resultLayout.removeAllViews();
                }
                LinearLayout recognitionView = resultBuilder.buildRecognitionResultView(result.getVisualClassification(), result.getDetectedFaces());

                resultLayout.addView(recognitionView);
            }
        }
    }

        private class ClassifyTaskResult {
        private final ClassifiedImages visualClassification;
        private final DetectedFaces detectedFaces;

        ClassifyTaskResult (ClassifiedImages vcIn, DetectedFaces dfIn) {
            visualClassification = vcIn;
            detectedFaces = dfIn;
        }

        ClassifiedImages getVisualClassification() { return visualClassification;}
        DetectedFaces getDetectedFaces() {return detectedFaces;}
    }

    private Bitmap fetchBitmapFromUri(Uri imageUri) {
        try {
            // Fetch the Bitmap from the Uri.
            Bitmap selectedImage = MediaStore.Images.Media.getBitmap(getContentResolver(), imageUri);

            // Fetch the orientation of the Bitmap in storage.
            String[] orientationColumn = {MediaStore.Images.Media.ORIENTATION};
            Cursor cursor = getContentResolver().query(imageUri, orientationColumn, null, null, null);
            int orientation = 0;
            if (cursor != null && cursor.moveToFirst()) {
                orientation = cursor.getInt(cursor.getColumnIndex(orientationColumn[0]));
            }
            if(cursor != null) {
                cursor.close();
            }

            // Rotate the bitmap with the found orientation.
            Matrix matrix = new Matrix();
            matrix.setRotate(orientation);
            selectedImage = Bitmap.createBitmap(selectedImage, 0, 0, selectedImage.getWidth(), selectedImage.getHeight(), matrix, true);

            return selectedImage;

        } catch (IOException e) {
            showDialog(R.string.error_title_default, e.getMessage(), true);
            e.printStackTrace();
            return null;
        }
    }

     private Bitmap resizeBitmapForWatson(Bitmap originalImage, float maxSize) {

        int originalHeight = originalImage.getHeight();
        int originalWidth = originalImage.getWidth();

        int boundingDimension = (originalHeight > originalWidth) ? originalHeight : originalWidth;

        float scale = maxSize / boundingDimension;

        Matrix matrix = new Matrix();
        matrix.postScale(scale, scale);

        originalImage = Bitmap.createBitmap(originalImage, 0, 0, originalWidth, originalHeight, matrix, true);

        return originalImage;
    }
}
```
This is the result from code:

  
![](https://github.com/ndarkangel2/Web.Cloud.Mobile.Programming/blob/master/Source/Lab4/pictures/6.png)


User can click on the take picture part:

 

![](https://github.com/ndarkangel2/Web.Cloud.Mobile.Programming/blob/master/Source/Lab4/pictures/7.png)

And this is the result of picture:

 

![](https://github.com/ndarkangel2/Web.Cloud.Mobile.Programming/blob/master/Source/Lab4/pictures/8.png)
This is the code for the calendar:
```

public class Calender extends AppCompatActivity {
    int monthString, dayString, yearString;

    CalendarView simpleCalendarView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_calender);
        simpleCalendarView = (CalendarView) findViewById(R.id.simpleCalendarView); // get the reference of CalendarView
        simpleCalendarView.setFocusedMonthDateColor(Color.RED); // set the red color for the dates of  focused month
        simpleCalendarView.setUnfocusedMonthDateColor(Color.BLUE); // set the yellow color for the dates of an unfocused month
        simpleCalendarView.setSelectedWeekBackgroundColor(Color.RED); // red color for the selected week's background
        simpleCalendarView.setWeekSeparatorLineColor(Color.GREEN); // green color for the week separator line
        // perform setOnDateChangeListener event on CalendarView
        simpleCalendarView.setOnDateChangeListener(new CalendarView.OnDateChangeListener() {
            @Override
            public void onSelectedDayChange(CalendarView view, int year, int month, int dayOfMonth) {
                // display the selected date by using a toast
                Toast.makeText(getApplicationContext(), dayOfMonth + "/" + month + "/" + year, Toast.LENGTH_LONG).show();
                monthString = month;
                dayString = dayOfMonth;
                yearString = year;

            }
        });
        Button butinsert = (Button) findViewById(R.id.addevent);
        butinsert.setOnClickListener(new View.OnClickListener() {

            @Override
            public void onClick(View v) {
                // TODO Auto-generated method stub
                insert();

            }
        });
    }
    public void insert() {
        Intent intent = new Intent(Intent.ACTION_INSERT,
                CalendarContract.Events.CONTENT_URI);
        // Add the calendar event details
        intent.putExtra(CalendarContract.Events.TITLE, "Web Class!");
        intent.putExtra(CalendarContract.Events.DESCRIPTION,
                "Learn Web & Mobile Programming");
        intent.putExtra(CalendarContract.Events.EVENT_LOCATION,
                "UMKC.com");
        Calendar startTime = Calendar.getInstance();
        Calendar startDate = Calendar.getInstance();
        startDate.set(Calendar.MONTH, monthString);
        startDate.set(Calendar.YEAR, yearString);
        startDate.set(Calendar.DAY_OF_MONTH, dayString);

        startDate.set(yearString, monthString, dayString);
        intent.putExtra(CalendarContract.EXTRA_EVENT_BEGIN_TIME,
                startTime.getTimeInMillis());
        intent.putExtra(CalendarContract.EXTRA_EVENT_ALL_DAY, true);
        // Use the Calendar app to add the new event.
        startActivity(intent);
    }
}
```
This is the result from the code:

 

![](https://github.com/ndarkangel2/Web.Cloud.Mobile.Programming/blob/master/Source/Lab4/pictures/9.png)


# 4.Layout:

This is the code for interface layout:
```
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".Budget">
    <EditText
        android:id="@+id/userAmount"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentEnd="true"
        android:layout_alignParentRight="true"
        android:layout_alignParentTop="true"
        android:layout_marginEnd="69dp"
        android:layout_marginRight="69dp"
        android:layout_marginTop="94dp"
        android:ems="10"
        android:hint="Enter your Spending"
        android:inputType="number|numberDecimal"
        android:singleLine="false"
        />

    <Spinner
        android:id="@+id/spinner"
        android:layout_width="215dp"
        android:layout_height="20dp"
        android:layout_alignParentTop="true"
        android:layout_alignStart="@+id/userAmount"
        android:layout_marginTop="153dp" />

    <Button
        android:id="@+id/enter"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"
        android:layout_alignStart="@+id/userAmount"
        android:layout_marginTop="194dp"
        android:text="Enter" />

    <Button
        android:id="@+id/view_all"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignEnd="@+id/view_Total"
        android:layout_alignTop="@+id/enter"
        android:text="View" />

    <Button
        android:id="@+id/view_Total"
        android:layout_width="203dp"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_alignStart="@+id/userAmount"
        android:layout_marginBottom="237dp"
        android:text="View total" />

    <Button
        android:id="@+id/delete"
        android:layout_width="203dp"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_alignStart="@+id/userAmount"
        android:layout_marginBottom="180dp"
        android:text="Delete" />

    <Button
        android:id="@+id/takePicture"
        android:layout_width="203dp"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"
        android:layout_alignStart="@+id/userAmount"
        android:layout_marginTop="260dp"
        android:onClick="onPhotoClick"
        android:text="Take Picture" />

    <Button
        android:id="@+id/signOut"
        android:layout_width="203dp"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_alignStart="@+id/userAmount"
        android:layout_marginBottom="26dp"
        android:text="Sign Out" />

    <Button
        android:id="@+id/recognizeItem"
        android:layout_width="203dp"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_alignStart="@+id/userAmount"
        android:layout_marginBottom="99dp"
        android:onClick="recognizeItemInScreen"
        android:text="Recognition" />

    <Button
        android:id="@+id/calender"
        android:layout_width="203dp"
        android:layout_height="wrap_content"
        android:layout_alignParentEnd="true"
        android:layout_alignParentTop="true"
        android:layout_marginEnd="70dp"
        android:layout_marginTop="22dp"
        android:onClick="openCalender"
        android:text="Calender" />
</RelativeLayout>
```







This is the result from the Code:

 
![](https://github.com/ndarkangel2/Web.Cloud.Mobile.Programming/blob/master/Source/Lab4/pictures/10.png)

