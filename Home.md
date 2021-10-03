# File Manager Component

![File Manager Component](wiki/img/component.jpg)

## introduction

This component allows you to manage a set of nodes that are in the form of files and folders.This component consists of tree parts that provide the following features for you:

- **_tree_**
* Display all nodes as a tree of files and folders, with the ability to collaps and expand folders and change active node by click on it
  
- **_view_**
* Display the list of files and folders in each node, in both tile and grid form
* Create new folders and add new files
* Open folders by double clicking on each one and viewing the list of nodes in it

- **_path_**
* Show the active node path
* Move between selected nodes in the user's previous clicks using the previous and next keys


## Structuring your component

Add last version of BasisCore client library to your project

```html
<script src="https://github.com/Manzoomeh/BasisCore.Client-v2/releases/download/v2.2.1/basiscore.min.js"></script>
```

add host object in script tag for define component options 

```html
<script>
const host = {
            repositories: {
                "bc.fileManager": "/basisCore.fileManager.component.js",
            },
            options: {
                gridViewFields: [
                    { fieldName: "title", title: "name" },
                    { fieldName: "uploadDate", title: "upload date" },
                    { fieldName: "mime", title: "type" },
                    { fieldName: "size", title: "size" },
                    { fieldName: "url", title: "operation" },
                ],
                tileViewFields: [
                    { fieldName: "title", title: "name" },
                    { fieldName: "uploadDate", title: "upload date" },
                    { fieldName: "size", title: "size" },
                    { fieldName: "url", title: "operation" },
                ],
                titleField: "title",
                orderField: "order",
                keyField: "id",
                mimeField: "mime",
                sizeField: "size",
                urlField: "url",

                api:{nodesApi: "server/nodes",
                    userPermissionApi: "server/userPermission" , 
                    userSettingApi: "server/userSetting"},
                
                culture:{
                        newFolder: 'create folder',
                        newFile: 'add file',
                        gridView: 'grid view',
                        tileView: 'tile view',
                        pathTitle: 'path',
                        folderName: 'folder name',
                        denyUploadMessage: "you don't have upload permit",
                        syncBtn: 'apply changes',
                        totalSize: 'permitted size',
                        usedSize:'used size',
                        uploadBtn: 'upload',
                        createFolderBtn: 'create',
                        fileSizeTitle: 'file Size'
                        }
                }
            }
</script>
```

This object consists of two keys:
* repositories: To call the main component file
  
* options : 
    * gridViewFields: list of fields for display in nodes grid view
    * tileViewFields: list of fields for display in nodes tile view
    * titleField: The name of the title field key in nodes json 
    * orderField: The name of the order field key in nodes json 
    * keyField: The name of the key field in nodes json 
    * mimeField: The name of the mime field key in nodes json 
    * sizeField: The name of the size field key in nodes json 
    * urlField: The name of the url field key in nodes json 
    * api : 
        * nodesApi: An address to call a set of user nodes
        * userPermissionApi: An address to call user access to use the various features of the component
        * userSettingApi: An address to call user settings
  
    * culture: this object displays the phrases to be printed in UI. These phrases can change in different languages


```html
<Basis core="component.bc.fileManager" run="atclient" fm-options="host.options">
```

By executing the component, the UI information is replaced with this command


