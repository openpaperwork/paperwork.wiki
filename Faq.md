### How to scan a lot of documents without waiting for the page orientation detection and the OCR ?

1. In the settings dialog, disable the OCR (OCR Lang: disabled)
2. Scan all you documents
3. Page orientation detection will be disabled (dependant on the OCR), so you may have to fix it manually
4. Application Menu (or menu "Document" in 0.1) -> Advanded -> Redo OCR on all the documents

### Where are Paperwork files located ?

By default:

* Configuration : ~/.config/paperwork.conf
* Index : ~/.local/share/paperwork
* Documents : ~/papers

The index is always updated according based on the documents. The modification time of each file is used to detected changes on the documents when Paperwork starts.


### How are the documents stored ?

See the page describing the [work directory organisation](https://github.com/jflesch/paperwork/wiki/Work-directory-organization)