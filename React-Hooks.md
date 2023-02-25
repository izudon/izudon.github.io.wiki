# [Web Dev Simplified](https://courses.webdevsimplified.com)

## Custom Hooks

### [20 - Custom Hooks #26-30:](https://courses.webdevsimplified.com/view/courses/react-hooks-simplified/1327246-custom-hooks/4121589-20-custom-hooks-26-30-useonlinestatus-userendercount-usedebuginformation-usehover-uselongpre)

#### 30 useLongPress
#### 29 useHover
#### 28 useDebugInformation
#### 27 useRenderCount
#### 26 useOnlineStatus

### [19 - Custom Hooks #21-25:](https://courses.webdevsimplified.com/view/courses/react-hooks-simplified/1327246-custom-hooks/4121574-19-custom-hooks-21-25-useclickoutside-usedarkmode-usecopytoclipboard-usecookie-usetranslatio)

#### 25 useTranslation
#### 24 useCookie
#### 23 useCopyToClipboard
#### 22 useDarkMode
#### 21 useClickOutside

### [18 - Custom Hooks #16-20:](https://courses.webdevsimplified.com/view/courses/react-hooks-simplified/1327246-custom-hooks/4121569-18-custom-hooks-16-20-usemediaquery-usegeolocation-usestatewithvalidation-usesize-useeffecto)

#### 20 useEffectOnce
#### 19 useSize
#### 18 useStateWithValidation
#### 17 useGeolocation
#### 16 useMediaQuery

### [17- Custom Hooks #11-15:](https://courses.webdevsimplified.com/view/courses/react-hooks-simplified/1327246-custom-hooks/4121581-17-custom-hooks-11-15-usescript-usedeepcompareeffect-useeventlistener-useonscreen-usewindowsi)

#### 15 useWindowSize
#### 14 useOnScreen
#### 13 useEventListener
#### 12 useDeepCompareEffect
#### 11 useScript

### [16 - Custom Hooks #6-10:](https://courses.webdevsimplified.com/view/courses/react-hooks-simplified/1327246-custom-hooks/4121586-16-custom-hooks-6-10-useprevious-usestatewithhistory-usestorage-useasync-usefetch)

#### 10 useFetch
#### 09 useAsync
#### 08 useStorage
#### 07 useStateWithHistory
#### 06 usePrevious

### [15 - Custom Hooks #1-5:](https://courses.webdevsimplified.com/view/courses/react-hooks-simplified/1327246-custom-hooks/4121583-15-custom-hooks-1-5-usetoggle-usetimeout-usedebounce-useupdateeffect-usearray)

#### 05 useArray
#### 04 useUpdateEffect
#### 03 useDebounce
#### 02 useTimeout
#### 01 useToggle

* 予想
  * 戻値 ``[ state, toggleState ]``
  * 引数 ``useToggle( initialVaue );``
* 実際
  * ``toggleState(・・引数なし・・)`` で 真偽逆転。  
    ``toggleState( true )`` で ``true`` に設定、  
    ``toggleState( false )`` で ``false`` に設定。  
    このアイデアは初めて見た。

### [14 - How To Create Custom Hooks](https://courses.webdevsimplified.com/view/courses/react-hooks-simplified/1327246-custom-hooks/4121572-14-how-to-create-custom-hooks)

#### 00 useLocalStorage

* 予想
  * 引数 ``useLocalStorage( key, defaultValue )``
  * 返値 ``[ value, setValue ]``  
    ``setValue`` によりステート変数 value の値も変化するほか、  
    同時に LocalStorage への保存もおこなわれる。
