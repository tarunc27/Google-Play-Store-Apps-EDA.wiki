* Removed duplicate records.

* Handled a corrupted row and dropped irrelevant entries.

Managed missing values:

* Filled missing Rating values based on app install categories.

* Converted Price strings to float and replaced non-numeric entries.

* Converted Size to megabytes (Size_MB), handling "Varies with device" values.

* Dropped rows with missing critical values in columns like Current Ver, Android Ver, Category, Type, and Genres.

* Converted appropriate columns to numeric or categorical types.