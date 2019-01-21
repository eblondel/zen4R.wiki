# zen4R - R Interface to Zenodo REST API

R Interface to Zenodo REST API

***

If you wish to sponsor ``zen4R``, do not hesitate to [contact me](mailto:emmanuel.blondel1@gmail.com)

***

**Table of contents**

[**1. Overview**](#package_overview)<br/>
[**2. Package status**](#package_status)<br/>
[**3. Credits**](#package_credits)<br/>
[**4. User guide**](#user_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.1 Installation](#install_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.2 Connect to Zenodo REST API](#ZenodoManager)<br/>
&nbsp;&nbsp;&nbsp;[4.3 Manage Zenodo record depositions](#ZenodoDeposit)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1 Create an empty record](#ZenodoDeposit-emptyRecord)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.2 Fill a record](#ZenodoDeposit-fill)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.3 Deposit/Update a record](#ZenodoDeposit-deposit)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.4 Publish a record](#ZenodoDeposit-publish)<br/>
&nbsp;&nbsp;&nbsp;[4.4 Manage Zenodo record deposition files](#ZenodoDepositFile)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.4.1 Upload file](#ZenodoDepositFile-upload)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.4.2 Get files](#ZenodoDepositFile-get)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.4.3 Delete file](#ZenodoDepositFile-delete)<br/>
[**5. Issue reporting**](#package_issues)<br/>

<a name="package_overview"/>

### 1. Overview and vision
***

TODO

<a name="package_status"/>

### 2. Development status
***

Development started on 2019-01-18 on Github. Not yet on CRAN, but coming soon.

<a name="package_credits"/>

### 3. Credits
***

(c) 2019, Emmanuel Blondel

Package distributed under MIT license.

If you use ``zen4R``, i would be very grateful if you can add a citation in your published work. By citing ``zen4R``, beyond acknowledging the work, you contribute to make it more visible and guarantee its growing and sustainability. You can get the preferred citation by running ```citation("zen4R)``` in R.

DOI: coming soon

<a name="user_guide"/>

### 4. User guide
***

<a name="install_guide"/>

#### 4.1 How to install zen4R in R

For now, the package can be installed from Github
```R
install.packages("devtools")
```
Once the devtools package loaded, you can use the install_github to install ``zen4R``. By default, package will be installed from ``master`` which is the current version in development (likely to be unstable). 

```R
require("devtools")
install_github("eblondel/zen4R")
```

<a name="ZenodoManager"/>

#### 4.2 Connect to Zenodo REST API 

The main entry point of ``zen4R`` is the ``ZenodoManager``. Some basic methods, such as listing licenses known by Zenodo, do not require the access_token. 

```R
zenodo <- ZenodoManager$new()
```

To use  deposit functions of ``zen4R``, you will need to specify the ``access_token``. This token can be created [here https://zenodo.org/account/settings/applications/tokens/new/]. 
```R
zenodo <- ZenodoManager$new(
   access_token = <your_token>, 
   logger = "INFO" # use "DEBUG" to see detailed API operation logs, use NULL if you don't want logs at all
)
```

By default, the ``zen4R`` **logger** is deactivated. To enable the logger, specify the level of log you wish as parameter of the above R code. Two logging levels are available:

* ``INFO``: will print the ``zen4R`` logs. Three types of messages can be distinguished: ``INFO``, ``WARN``, ``ERROR``. The latter is generally associated with a ``stop`` and indicate an blocking error for the R method executed.
* ``DEBUG`` will print the above ``zen4R`` logs, and report all logs from HTTP requests performed with ``cURL``

<a name="ZenodoDeposit"/>

#### 4.3 Manage Zenodo record depositions

<a name="ZenodoDeposit-emptyRecord"/>

##### 4.3.1 Create an empty record

TODO

<a name="ZenodoDeposit-fill"/>

##### 4.3.2 Fill a record

TODO

<a name="ZenodoDeposit-deposit"/>

##### 4.3.3 Deposit/update a record

TODO

<a name="ZenodoDeposit-publish"/>

##### 4.3.4 Publish a record

TODO


<a name="ZenodoDepositFile"/>

#### 4.4 Manage Zenodo record deposition files

<a name="ZenodoDepositFile-upload"/>

##### 4.4.1 Upload file

With ``zen4R``, it is very easy to upload a file to a record deposition. The record should first deposited on Zenodo. To upload a file, the following single line can be used, where the file ``path`` is specified and the record deposition ``id`` to which the file should be uploaded:

```r
zenodo$uploadFile("path/to/your/file", myrec$id)
```

<a name="ZenodoDepositFile-get"/>

##### 4.4.2 Get files

To get the list of files attached to a record, you can specify the following method adding the record ``id``:

```r
zen_files <- zenodo$getFiles(myrec$id)
```
This retrieves a list of files. Each file has a unique ``id``, that can be used to for file deletion.

<a name="ZenodoDepositFile-delete"/>

##### 4.4.3 Delete file

The following example shows how to delete the first file attached to the record defined earlier. To delete a file, we need to specify both the record and file identifiers:

```r
zenodo$deleteFile(myrec$id, zen_files[[1]]$id)
```

<a name="package_issues"/>

### 5. Issue reporting
***

Issues can be reported at https://github.com/eblondel/zen4R/issues

