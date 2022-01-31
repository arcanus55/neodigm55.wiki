# Neodigm 55 [Easy JavaScript Popups](https://thescottkrause.com/emerging_tech/neodigm55_ux_library/)
## Neodigm 55 Usage Cheat-sheet (Wiki)

> Neodigm 55 is an eclectic JavaScript UX micro-library. The lightweight components come together in a unique way that will make your website playful and fun.

> Neodigm 55 Popups are “declarative”. That means that you simply add a tag to your existing HTML. No JavaScript required. You can use JavaScript if you want however it's not necessary.

***
## Open a new Popup with JavaScript

```
neodigmSodaPop.autoOpen('myPopup_id')
```


## Close a Popup with JavaScript

```
neodigmSodaPop.close()
```


## Shake the current Popup with JavaScript

```
neodigmSodaPop.shake()
```


## Open a new Popup and Shake with JavaScript

```
neodigmSodaPop.autoOpen('myPopup_id').shake()
```


## Turn on Marquee display when any Popup is opened

```
window.addEventListener('DOMContentLoaded', ( ev ) => {
    setTimeout(function(){
        if( neodigmSodaPop && neodigmMarquee ) neodigmSodaPop.setOnAfterOpen( function(){
            neodigmMetronome.init()
            neodigmMarquee.init()
        })            
    }, 3200)
});
```


## Fire a Google Analytics event when a Popup is opened

Configure Google Tab Manager events for the following dataLayer tags:
* n55_gtm_dl_toast (Toast message)
* n55_gtm_dl_pop_open (A Soda Pop opened)
* n55_gtm_dl_pop_close (A Soda Pop Closed)


## Automatically open a popup when the URI contains the id of a popup

```
setTimeout(()=>{  //  autoOpen if in query string
    let autoOpenParm = new URLSearchParams( document.location.search )
    autoOpenParm = autoOpenParm.get("autoOpen")
    if( autoOpenParm && neodigmSodaPop ) {  // Callback by nameing convention
        if (typeof window[autoOpenParm] === "function") neodigmSodaPop.setOnAfterOpen( window[autoOpenParm] )
        neodigmSodaPop.autoOpen( autoOpenParm )
    }
},876)
```

<p align="center">
  <a target="_blank" href="https://thescottkrause.com/emerging_tech/neodigm55_ux_library/">
    <img src="https://neodigm.github.io/brand_logo_graphic_design/fantastic/discerning/25.webp" title="Infographics, UX, PWA, Typescript, Svelte, ThreeJS, Vue, and WASM" alt="TypeScript ⚡ WASM ✨ Svelte">
  </a>
</p>

<p align="center">
  <a target="_blank" href="https://thescottkrause.com/emerging_tech/neodigm55_ux_library/">
    <img src="https://user-images.githubusercontent.com/3151842/150714949-6392433d-c80a-442e-a5db-c3597d42358f.jpg" title="UX TypeScript ⚡ WASM ✨ Three.js Svelte">
  </a>
</p>
