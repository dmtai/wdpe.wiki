## General information

wdpe injects data at the end of the section at OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY].VirtualAddress, which stores WIN_CERTIFICATE structures with signature data. The OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY] structure and address data from its VirtualAddress field do not participate in the calculation of the hash for the digital signature of the file, so they can be modified. Library modifies these sections and writes data to them without damaging or invalidating the file signature. Also wdpe when writing data recalculates and updates the checksum of the file. The checksum section also does not participate in the hash calculation for digital signature, so it can be changed.

Only writing data to signed files is supported. If you need to write data to an unsigned file, consider, for example, writing data to the file's resources (see winapi UpdateResource).

### Two sets of functions
The wdpe library can write data either in its wdpe format, adding some additional information for more convenient work, or can only write user data.

A set of functions that write, read, delete data in wdpe format, and also check the presence of data: **wdpe::write, wdpe::read, wdpe::delete_payload, wdpe::is_payload_present**.

To inject data exactly as it was transferred, use the *_raw_data functions: **wdpe::write_raw_data, wdpe::read_raw_data, wdpe::delete_raw_data**. They work similarly to the function described for working with the wdpe format, but do not add additional data and do not check the checksum.

***These two sets of functions are not compatible with each other. Use either the first or the second to work with one file.***

### wdpe format

The wdpe data format consists of the following data blocks: injected user data | checksum of injected user data | size of injected user data | address of injected user data | signature: 0x90 0x83 0x97 0x82.

### Algorithm for writing and reading data

Writing data in wdpe(wdpe::write) format occurs as follows:
1. OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY] is read from the file.
2. The checksum of the written data for verification is calculated.
3. Data in wdpe format is written to the end of the section by address OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY].VirtualAddress, also if necessary
zero bytes are added for alignment.
4. The OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY].Size field in the file is overwritten with a new size section to which the data was written.
5. The file checksum is calculated and the checksum value in the PE file is updated.

Reading data in wdpe(wdpe::read) format occurs as follows:
1. OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY] is read from the file.
2. From the end of the section to the address OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY].VirtualAddress searching for signature 0x90 0x83 0x97 0x82 in a range of up to 11 characters (maximum 7 zero alignment bytes and 4 signature bytes).
3. Next, if the signature is successfully found, the checksum of the injected data and the injected user data themselves are read.
4. Their checksum is calculated and compared with the one that was read from the file.
5. If everything went well, the data is returned to the user, otherwise the corresponding error is returned.

### Reading OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY]

Data is written to the end of the section at OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY].VirtualAddress, which has the size OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY].Size. If you need to consider them with your own means, and not using wdpe, you can get the structure
OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY] using wdpe::read_image_dir_entry_security and start reading data from its end image_data_directory.VisualAddress + image_data_directory.Size (but do not forget that at the end of the section, after the injected data may have zero alignment bytes).

### Deleting authenticode digital signature.

You can delete the digital signature of a file using wdpe::delete_auth_signature, it will clear the section with WIN_CERTIFICATE structures at OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY].VirtualAddress and update structure OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY], as well as the checksum of the file.

## Functions and classes documentation

 Functions/classes              | Descriptions                                
--------------------------------|---------------------------------------------
` void ` `delete_payload` `(const std::string& file_path)`            | Deletes data(previously written in the wdpe library format using wdpe::write) without invalidating and breaking the authenticode digital signature. Updates the checksum of the file. 
` void ` `write` `(const std::string& file_path, const char* data, uint32_t size)`            | Packages data into the wdpe library format and writes it to the file without invalidating and breaking the authenticode digital signature. Updates the checksum of the file. If data was previously written, overwrites it. 
` std::vector<char> ` `read` `(const std::string& file_path)`            | Reads data previously written in the wdpe library format(using wdpe::write). Checks the checksum of read data. If the data was damaged, an exception is thrown. 
` bool ` `is_payload_present` `(const std::string& file_path)`            | Checks if the file contains injected data in wdpe format (i.e. written using wdpe::write). 
` void ` `delete_raw_data` `(const std::string& file_path, uint32_t data_addr)`            | Deletes data(previously written using wdpe::write_raw_data) without invalidating and breaking the authenticode digital signature. Updates the checksum of the file. 
` uint32_t ` `write_raw_data` `(const std::string& file_path, const char* data, uint32_t size)`            | Writes data to the file without invalidating and breaking the authenticode digital signature. Updates the checksum of the file. Adds alignment in multiples of 8. If data has already been written, the new data will be written to the end of the section with it(after zero alignment bytes). 
` std::vector<char> ` `read_raw_data` `(const std::string& file_path, uint32_t data_addr, uint32_t size)`            | Reads data previously written using wdpe::write_raw_data. 
`image_data_directory` `read_image_dir_entry_security` `(const std::string& file_path)`            | Reads OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY]. The data injected by the wdpe library is located at the end of this section. Can be useful for reading injected data from the end of the section by address wdpe::pe::image_data_directory.virtual_address. 
` void ` `delete_auth_signature` `(const std::string& file_path)`            | Deletes the authenticode digital signature of the file. The injected data will also be deleted. If there is no signature, it does nothing. 
` class ` `wdpe::wdpe_error` | Base class of wdpe library exceptions.
` class ` `wdpe::payload_corrupted` | Thrown when the injected data is corrupted.
` class ` `wdpe::unknown_file_format` | Thrown when the file format is unknown.
` class ` `wdpe::invalid_data_addr` | Thrown when the injected data address is invalid.
` class ` `wdpe::auth_signature_not_found` | Thrown when the file is not signed.
` struct ` `wdpe::image_data_directory` | IMAGE_DATA_DIRECTORY PE-file structure(see winapi IMAGE_DATA_DIRECTORY struct).
---
#### ` void ` ` delete_payload ` `(const std::string& file_path)`

Deletes data(previously written in the wdpe library format using wdpe::write) without invalidating and breaking the authenticode digital signature. Updates the checksum of the file.

**Parameters**

* `file_path` supplies path to the file with data. 

**Exceptions**

* `std::ios_base::failure` if there is a problem opening/writing/reading the file. 

* `wdpe::unknown_file_format` if the file is not in PE format or the data stored at the security directory file offset is not at the end of the file.. 

* `wdpe::payload_corrupted` if the injected data is corrupted and its address cannot be determined.

* `std::system_error` if an error occurs when calling the system function to delete data from the file.
---
#### ` void ` `write` `(const std::string& file_path, const char* data, uint32_t size)` 

Packages data into the wdpe library format and writes it to the file without invalidating and breaking the authenticode digital signature. Updates the checksum of the file. If data was previously written, overwrites it. 

**Parameters**

* `file_path` supplies the path to the file to write data to. 

* `data` supplies pointer to data to write. 

* `size` supplies size of written data. 

**Exceptions**

* `std::ios_base::failure` if there is a problem opening/writing/reading the file. 

* `wdpe::unknown_file_format` if the file is not in PE format or the data stored at the security directory file offset is not at the end of the file.. 

* `wdpe::payload_corrupted` if, when overwriting a previously written payload, it is discovered that it is corrupted and cannot be overwritten correctly. 

* `wdpe::auth_signature_not_found` if the file isn't signed.

* `std::system_error` if an error occurs when calling the system function to delete data from the file when overwriting.
---
#### `std::vector<char> ` `read` `(const std::string& file_path)` 

Reads data previously written in the wdpe library format using wdpe::write. Checks the checksum of read data. If the data was damaged, an exception is thrown. 

**Parameters**

* `file_path` supplies path to the file with data. 

**Returns**

std::vector<char> with the read data. If there is no data, an empty vector will be returned. 

**Exceptions**

* `std::ios_base::failure` if there is a problem opening/writing/reading the file. 

* `wdpe::unknown_file_format` if the file isn't in PE format. 

* `wdpe::payload_corrupted` if the injected data is corrupted.
---
#### ` bool ` `is_payload_present` `(const std::string& file_path)` 

Checks if the file contains injected data in wdpe format (i.e. written using wdpe::write). 

**Parameters**

* `file_path` supplies path to the file with data. 

**Returns**

true if wdpe payload is present, false otherwise. 

**Exceptions**

* `std::ios_base::failure` if there is a problem opening/writing/reading the file. 

* `wdpe::unknown_file_format` if the file isn't in PE format.
---
#### ` void ` `delete_raw_data` `(const std::string& file_path, uint32_t data_addr)` 

Deletes data(previously written using wdpe::write_raw_data) without invalidating and breaking the authenticode digital signature. Updates the checksum of the file.

**Parameters**

* `file_path` supplies path to the file with data. 

* `data_addr` supplies address of the data in the file returned by wdpe::write_raw_data. 

**Exceptions**

* `std::ios_base::failure` if there is a problem opening/writing/reading the file. 

* `wdpe::unknown_file_format` if the file is not in PE format or the data stored at the security directory file offset is not at the end of the file.. 

* `wdpe::invalid_data_addr` if address of the data in the file is invalid.

* `std::system_error` if an error occurs when calling the system function to delete data from the file.
---
#### ` uint32_t ` `write_raw_data` `(const std::string& file_path, const char* data, uint32_t size)` 

Writes data to the file without invalidating and breaking the authenticode digital signature. Updates the checksum of the file. Adds alignment in multiples of 8. If data has already been written, the new data will be written to the end of the section with it(after zero alignment bytes).

**Parameters**

* `file_path` supplies the path to the file to write data to. 

* `data` supplies pointer to data to write. 

* `size` supplies size of written data. 

**Returns**

uint32_t with address of written data in the file. 

**Exceptions**

* `std::ios_base::failure` if there is a problem opening/writing/reading the file. 

* `wdpe::unknown_file_format` if the file is not in PE format or the data stored at the security directory file offset is not at the end of the file.. 

* `wdpe::auth_signature_not_found` if the file isn't signed.
---
#### ` std::vector<char> ` `read_raw_data` `(const std::string& file_path, uint32_t data_addr, uint32_t size)` 

Reads data previously written using wdpe::write_raw_data. 

**Parameters**

* `file_path` supplies path to the file with data. 

* `data_addr` supplies address of the data in the file. 

* `size` supplies size of the data in bytes. If size == 0, the written data will be read starting at the passed address, including zero alignment bytes. 

**Returns**

std::vector<char> with the read data. 

**Exceptions**

* `std::ios_base::failure` if there is a problem opening/writing/reading the file. 

* `wdpe::unknown_file_format` if the file isn't in PE format. 

* `wdpe::invalid_data_addr` if address of the data in the file is invalid.
---
#### `image_data_directory` `read_image_dir_entry_security` `(const std::string& file_path)` 

Reads OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_SECURITY]. The data injected by the wdpe library is located at the end of this section. Can be useful for reading injected data from the end of the section by address wdpe::pe::image_data_directory.virtual_address. 

**Parameters**

* `file_path` supplies path to the file. 

**Returns**

wdpe::image_data_directory with virtual_address that contains the address of the section with digital signature data and data injected by the wdpe library and size of this section. 

**Exceptions**

* `std::ios_base::failure` if there is a problem opening/writing/reading the file. 

* `wdpe::unknown_file_format` if the file isn't in PE format.
---
#### ` void ` `delete_auth_signature` `(const std::string& file_path)` 

Deletes the authenticode digital signature of the file. The injected data will also be deleted. If there is no signature, it does nothing. 

**Parameters**

* `file_path` supplies path to the signed file. 

**Exceptions**

* `std::ios_base::failure` if there is a problem opening/writing/reading the file. 

* `wdpe::unknown_file_format` if the file is not in PE format or the data stored at the security directory file offset is not at the end of the file..
---
## class `wdpe::wdpe_error` 

```
class wdpe::wdpe_error
  : public std::runtime_error
```  

Base class of wdpe library exceptions.

## class `wdpe::payload_corrupted` 

```
class wdpe::payload_corrupted
  : public wdpe::wdpe_error
```  

Thrown when the injected data is corrupted.

## class `wdpe::unknown_file_format` 

```
class wdpe::unknown_file_format
  : public wdpe::wdpe_error
```  

Thrown when the file format is unknown.

## class `wdpe::invalid_data_addr` 

```
class wdpe::invalid_data_addr
  : public wdpe::wdpe_error
```  

Thrown when the injected data address is invalid.

## class `wdpe::auth_signature_not_found` 

```
class wdpe::auth_signature_not_found
  : public wdpe::wdpe_error
```  

Thrown when the file is not signed.

## struct `wdpe::image_data_directory` 

IMAGE_DATA_DIRECTORY PE-file structure(see winapi IMAGE_DATA_DIRECTORY struct).

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint32_t ` `virtual_address` | Section address.
`public uint32_t ` `size` | Section size.