* [Step 1: Dependencies](#Step1)
* [Step 2: Database](#Step2)
* [Step 3: ContentProvider](#Step3)
* [Step 4: Task Service](#Step4)

## <a name="Step1"></a>Step 1: Dependencies
### pom.xml
```xml
<dependency>
    <groupId>liaison.mobi</groupId>
    <artifactId>loader</artifactId>
    <version>0.1.0</version>
</dependency>
```
### build.gradle
```java
dependencies {
    compile 'mobi.liason:loaders:0.1.0'
}
```
## <a name="Step2"></a>Step 2: Database
### SampleDatabaseHelper.java
You'll need to set up access to your database with the following class. The static getter is to ensure that you still have direct access to the database.
```java
import mobi.liaison.loaders.Content;
import mobi.liaison.loaders.DatabaseHelper;

public class SampleDatabaseHelper extends DatabaseHelper {

    private static final String DATA_BASE_NAME = "SampleDataBaseName";
    private static final int VERSION = 1;

    public SampleDatabaseHelper(Context context) {
        super(context, DATA_BASE_NAME, VERSION);
    }

    @Override
    public List<Content> getContent(final Context context) {
        final List<Content> contentList = new ArrayList<Content>();
        //TODO: add Content
        return contentList;
    }
}
```
## <a name="Step3"></a>Step 3: ContentProvider
The content provider will host all of the data for your Models and ViewModels. Read more about [ContentProviders](http://developer.android.com/guide/topics/providers/content-providers.html) if you are unfamiliar with the concept.
### strings.xml
```xml
    <string name="authority">sample.authority.com</string>
```
### SampleProvider.java
```java
import mobi.liaison.loaders.DatabaseHelper;
import mobi.liaison.loaders.Path;
import mobi.liaison.loaders.Provider;
import mobi.liaison.loaders.UriUtilities;

public class SampleProvider extends Provider {
    @Override
    public String getAuthority(final Context context) {
        return getProviderAuthority(context);
    }

    public static String getProviderAuthority(final Context context) {
        final Resources resources = context.getResources();
        final String authority = resources.getString(R.string.authority);
        return authority;
    }

    @Override
    protected DatabaseHelper onCreateDatabaseHelper(Context context) {
        return new SampleDatabaseHelper(context);
    }

    public static Uri getUri(final Context context, final Path path, final Object... objects) {
        final String authority = getProviderAuthority(context);
        return UriUtilities.getUri(ContentResolver.SCHEME_CONTENT, authority, path, objects);
    }
}
```
### AndroidManifest.xml
Under the `<application>` section
```xml
<provider
    android:name=".SampleProvider"
    android:exported="false"
    android:authorities="@string/authority" />
```