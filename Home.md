In order to test pixymeta_android metadata API, we created a simple Eclipse Android project called MyAndroidApp.

The main part of the test is inside the onCreate() method which is shown below:


		protected void onCreate(Bundle savedInstanceState) {
			super.onCreate(savedInstanceState);
			setContentView(R.layout.activity_main);	
			ImageView image = (ImageView) findViewById(R.id.test_image);
			InputStream fin = getResources().openRawResource(
					getResources().getIdentifier("nikon",
					"raw", getPackageName()));
			InputStream fin2 = getResources().openRawResource(
					getResources().getIdentifier("table",
					"raw", getPackageName()));
			ByteArrayOutputStream fout = new ByteArrayOutputStream();
			Map<MetadataType, Metadata> metadataMap = null;
			try {
				_8BIM thumbnail = null;
				metadataMap = Metadata.readMetadata(fin);
				IRB irb = (IRB)metadataMap.get(MetadataType.PHOTOSHOP);
				if(irb != null)
					thumbnail = irb.getThumbnailResource();
				if(thumbnail == null) {
					Exif exif = (Exif)metadataMap.get(MetadataType.EXIF);
					ExifThumbnail exifThumbnail = exif.getThumbnail();
					if(exifThumbnail != null) { // Convert ExifThumbnail to ThumbnailResource and insert into image
						if(exifThumbnail.getRawImage() != null)
							thumbnail = new ThumbnailResource(exifThumbnail.getRawImage());
						else if(exifThumbnail.getDataType() == Thumbnail.DATA_TYPE_KJpegRGB)
							thumbnail = new ThumbnailResource(ImageResourceID.THUMBNAIL_RESOURCE_PS5, exifThumbnail.getDataType(), exifThumbnail.getWidth(), exifThumbnail.getHeight(), exifThumbnail.getCompressedImage());
					}
				}
				// Insert JPEG quality 8BIM
				_8BIM jpegQuality = new JPEGQuality(JPEGQuality.Quality.QUALITY_10_MAXIMUM, 
						JPEGQuality.Format.FORMAT_STANDARD, JPEGQuality.ProgressiveScans.PROGRESSIVE_5_SCANS);		
				// Insert JPEG version info 8BIM
				_8BIM versionInfo = new VersionInfo(1, true, "Writer", "Reader", 1);
				// Insert IPTC_NAA 8BIM
				IPTC_NAA iptc = new IPTC_NAA();
				iptc.addDataSet(new IPTCDataSet(IPTCRecord.APPLICATION, IPTCApplicationTag.COPYRIGHT_NOTICE.getTag(), "Copyright 2014-2015, yuwen_66@yahoo.com"));
				iptc.addDataSet(new IPTCDataSet(IPTCApplicationTag.KEY_WORDS.getTag(), "Welcome 'icafe' user!"));
				iptc.addDataSet(new IPTCDataSet(IPTCApplicationTag.CATEGORY.getTag(), "ICAFE"));
				
				Metadata.insertIRB(fin2, fout, Arrays.asList(jpegQuality, thumbnail, versionInfo, iptc), true);
				fin.close();
				fin2.close();
				fout.close();
			} catch (IOException e) {
				image.setImageResource(R.drawable.ic_launcher);
			}
			
			FileOutputStream outputStream;

			try {
				outputStream = openFileOutput("thumbnail-inserted.jpg", MODE_WORLD_READABLE);
				outputStream.write(fout.toByteArray());
				outputStream.close();
			} catch (Exception e) {
				Bitmap bMap = BitmapFactory.decodeByteArray(fout.toByteArray(), 0, fout.toByteArray().length);
				image.setImageBitmap(bMap);
			}
		}


We first create an `ImageView ` just to show some image so we know it's working when the application is launched (or show some other image when something goes wrong)

      ImageView image = (ImageView) findViewById(R.id.test_image);

We continue by opening two input streams and one temp output stream:

      InputStream fin = getResources().openRawResource(
	           getResources().getIdentifier("nikon",
	            "raw", getPackageName()));
      InputStream fin2 = getResources().openRawResource(
	            getResources().getIdentifier("table",
	            "raw", getPackageName()));
      ByteArrayOutputStream fout = new ByteArrayOutputStream();

We are going to extract the EXIF thumbnail from the first input stream and insert it into the second input stream as PHOTOSHOP 8BIM thumbnail along with other PHOTOSHOP 8BIM blocks. The `ByteArrayOutputStream` is for temporary image output.

Next, we define a map to be used to read metadata from the first input stream:

      Map<MetadataType, Metadata> metadataMap = null;

Then the following code try to read metadata, get EXIF thumbnail from the metadata. If it finds a EXIF thumbnail from the metadata, it converts it to a PHOTOSHOP thumbnail and wraps it into a `_8BIM` object.

      _8BIM thumbnail = null;
      metadataMap = Metadata.readMetadata(fin);
      IRB irb = (IRB)metadataMap.get(MetadataType.PHOTOSHOP);
      if(irb != null)
	    thumbnail = irb.getThumbnailResource();
 	    if(thumbnail == null) {
	       Exif exif = (Exif)metadataMap.get(MetadataType.EXIF);
	       ExifThumbnail exifThumbnail = exif.getThumbnail();
	       if(exifThumbnail != null) { // Convert ExifThumbnail to ThumbnailResource and insert into image
		  if(exifThumbnail.getRawImage() != null)
		     thumbnail = new ThumbnailResource(exifThumbnail.getRawImage());
		  else if(exifThumbnail.getDataType() == Thumbnail.DATA_TYPE_KJpegRGB)
	   	     thumbnail = new ThumbnailResource(ImageResourceID.THUMBNAIL_RESOURCE_PS5,   exifThumbnail.getDataType(), exifThumbnail.getWidth(), exifThumbnail.getHeight(), exifThumbnail.getCompressedImage());
	    }
      }
      // Create a JPEGQuality _8BIM
      _8BIM jpegQuality = new JPEGQuality(JPEGQuality.Quality.QUALITY_10_MAXIMUM, 
					JPEGQuality.Format.FORMAT_STANDARD, JPEGQuality.ProgressiveScans.PROGRESSIVE_5_SCANS);
     
We keep creating another two `_8BIM`:

      // Create a JPEG version info 8BIM
     _8BIM versionInfo = new VersionInfo(1, true, "Writer", "Reader", 1);
      // Create an IPTC _8BIM
      IPTC_NAA iptc = new IPTC_NAA();
      iptc.addDataSet(new IPTCDataSet(IPTCRecord.APPLICATION, IPTCApplicationTag.COPYRIGHT_NOTICE.getTag(), "Copyright 2014-2015, yuwen_66@yahoo.com"));
      iptc.addDataSet(new IPTCDataSet(IPTCApplicationTag.KEY_WORDS.getTag(), "Welcome 'icafe' user!"));
      iptc.addDataSet(new IPTCDataSet(IPTCApplicationTag.CATEGORY.getTag(), "ICAFE"));

And finally insert them into a JPEG image as PHOTOSHOP APP13 segment:

      Metadata.insertIRB(fin2, fout, Arrays.asList(jpegQuality, thumbnail, versionInfo, iptc), true);

The launched app is supposed to look like this:

 ![myandroidapp](https://github.com/dragon66/MyAndroidApp/raw/master/images/launched.png)

The output image with the metadata inserted can be downloaded from the Eclipse DDMS perspective. Click the DDMS perspective will bring us to the following window:
 ![myandroidapp](https://github.com/dragon66/MyAndroidApp/raw/master/images/DDMS.png)

On the right hand side, under the data->data->com.example.myandroidapp->files, there is a file named thumbnail-inserted.jpg. Click the arrow on the right upper part of the window and you can save the image on your computer. Open it with tools like "XnViewMP" or "JPEGsnoop", you will be able to see the thumbnail and other metadata inserted.

The following is the saved image:
 ![myandroidapp](https://github.com/dragon66/MyAndroidApp/raw/master/images/thumbnail-inserted.jpg)

The image actually contains Google depth map information in XMP format as multiple JPEG APP1 segments which is a different topic and details about it can be found [here](http://stackoverflow.com/questions/21743418/adding-8bim-profile-metadata-to-a-tiff-image-file/28258360#28258360).
 
NOTE: the thumbnail is a from the first input stream, so it's looks different from the saved main image. We did it on purpose to make it clear a thumbnail could be something completely different from the main image.