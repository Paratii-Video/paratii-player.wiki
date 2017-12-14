# Some documentation for developers

**The idea is that these pages will contain useful information for developers on the Paratii player. At the moment, it is  just a start.**

The place to start out in any case is the [README file](https://github.com/Paratii-Video/paratii-player/blob/master/README.md)

## Modals

### Usage:
```javascript
    import { showModal, hideModal } from '/imports/lib/utils.js'
    showModal('showSeed') // will open the 'showSeed' modal 
    hideModal() // will hide any open modal
```
### Options
```javascript
    showModal('createNewWallet', {backdrop: 'static'}) // will open createNewWallet with the given options
    showModal('editProfileInfo', { wrapperClass: 'wide'}) // to open a more "wide" modal(e.g. edit profile)
```

## Warnings and alerts

### Usage:
```javascript
    import {
        showGlobalAlert, hideGlobalAlert
        showModalAlert, hideModalAlert
    } from '/imports/lib/utils.js'


    showGlobalAlert('<strong>Your message here</strong>. Some text in here')
    hideGlobalAlert()

    showModalAlert('<strong>Your message here</strong>. Some text in here')
    hideModalAlert()
```

### Options
#### Styles

```javascript
showGlobalAlert('<strong>Your message here</strong>. Some text in here')
showModalAlert('<strong>Your message here</strong>. Some text in here')
```
![image](https://user-images.githubusercontent.com/320157/32523750-dd64e61c-c403-11e7-8861-359a443acdb4.png)

```javascript
showGlobalAlert('<strong>Your message here</strong>. Some text in here', 'success')
showModalAlert('<strong>Your message here</strong>. Some text in here', 'success')
```
![image](https://user-images.githubusercontent.com/320157/32523837-3a861e4c-c404-11e7-8fdd-d064b28182a9.png)

```javascript
showGlobalAlert('<strong>Your message here</strong>. Some text in here', 'warning')
showModalAlert('<strong>Your message here</strong>. Some text in here', 'warning')
```
![image](https://user-images.githubusercontent.com/320157/32523899-805d1786-c404-11e7-9ef3-488d6aa3981c.png)

```javascript
showGlobalAlert('<strong>Your message here</strong>. Some text in here', 'error')
showModalAlert('<strong>Your message here</strong>. Some text in here', 'error')
```
![image](https://user-images.githubusercontent.com/320157/32523951-b38b0b54-c404-11e7-82ea-12ed64466af0.png)


#### Buttons
```javascript
showGlobalAlert('<strong>globalAlert</strong> and <strong>modalAlert</strong> You can <a href="/profile">go to a page</a> or <a href="/profile" data-showmodal="confirmLogout">open a modal</a> or <a href="/profile" data-showmodal="confirmLogout" data-closealert>open a modal and close the alert</a>', 'error')
```
- `href="/page"` works fine;
- `data-showmodal="modaltemplate"` on a <a> to open a modal;
- `data-closealert` to close the current alert.

![image](https://user-images.githubusercontent.com/320157/32524028-09ad6298-c405-11e7-9c49-9e8f20e3b533.png)



## Main loader

### Usage:
```javascript
    import { showLoader, hideLoader } from '/imports/lib/utils.js'
    showLoader('Something is loading')
    hideLoader()
```
### Options

#### Phrases transition if receive an array instead of a string
```javascript
let arrayPhrases = ['Your phrase one', 'Your phrase two', 'Your phrase three']
showLoader(arrayPhrases)
```
![](https://user-images.githubusercontent.com/320157/33967538-0251b938-e04b-11e7-8560-da1893840e5f.gif)

#### Items list on top if receive a second array
```javascript 
let phrases = ['Your phrase one', 'Your phrase two', 'Your phrase three']
let items =  ['<strong>Your item</strong> here', 'Then you can add <strong>other item</strong> here', 'Another <strong>item</strong> here']

showLoader(phrases, items)
```
![mainloader02](https://user-images.githubusercontent.com/320157/33967562-1f6e8212-e04b-11e7-9fcc-9b90e149b70a.gif)
