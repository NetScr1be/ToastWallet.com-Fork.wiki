# Delete Toast Wallet

## Windows

-- Version
--- C:\Windows\system32>systeminfo | findstr /B /C:"OS Name" /C:"OS Version"
--- OS Name:                   Microsoft Windows 7 Home Premium
--- OS Version:                6.1.7601 Service Pack 1 Build 7601

## Browser:Opera

-- Version (via Help > About)
--- Version:57.0.3098.106
--- System:Windows 7 32-bit
--- Browser identification
---- Mozilla/5.0 (Windows NT 6.1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36 OPR/57.0.3098.106

--- Paths
---- Install:	C:\Program Files\Opera
---- Profile:	C:\Users\<UserName>\AppData\Roaming\Opera Software\Opera Stable
---- Cache:		C:\Users\<UserName>\AppData\Local\Opera Software\Opera Stable

## Browser version

- >>>***MAKE SURE THERE ARE NO TABS SHOWING CURRENT WALLET***<<<

- open explorer
-- navigate to C:\Users\<UserName>\AppData\Roaming\Opera Software\Opera Stable\IndexedDB
-- rename https_toastwallet.com_0.indexeddb.leveldb (prefix it with 'Old'
	--- this allows restoring previous version by renaming/deleting new folder and renaming old one back to original name
	--- ignore https_toastwallet.com_0.indexeddb.blob

- open browser to https://toastwallet.com/browser/index.html
-- should open to license agreement
-- there will be a new folder named https_toastwallet.com_0.indexeddb.leveldb in C:\Users\<UserName>\AppData\Roaming\Opera Software\Opera Stable\IndexedDB

===END=== 