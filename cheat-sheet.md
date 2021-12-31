# Neodigm 55 [Easy JavaScript Popups](https://thescottkrause.com/emerging_tech/neodigm55_ux_library/)
## Neodigm 55 Usage Cheat-sheet

> Neodigm 55 is an eclectic JavaScript UX micro-library. The lightweight components come together in a unique way that will make visiting your website playful and fun.

> Neodigm 55 Popups are “declarative”. That means that you simply add a tag to your existing HTML. No JavaScript required. You can use JavaScript if you want however it's not necessary.

***
## Open a new Popup with JavaScript

`neodigmSodaPop.autoOpen('myPopup_id')`


## Close a Popup with JavaScript

`neodigmSodaPop.close()`


## Shake the current Popup with JavaScript

`neodigmSodaPop.shake()`


## Open a new Popup and Shake with JavaScript

`neodigmSodaPop.autoOpen('myPopup_id').shake()`

## Open more than one Popup in sequence in JavaScript

`<script>
function daisyChain( sId ){
    neodigmSodaPop.close();
    setTimeout(function(){
        neodigmSodaPop.autoOpen( sId )
    },600)
}
</script>`


## Turn on Marquee display when a Popup is opened

`    setTimeout(function(){ if( neodigmSodaPop && neodigmMarquee ) neodigmSodaPop.setOnAfterOpen( function(){
        neodigmMetronome.init()
        neodigmMarquee.init()
        }
        ) }, 4800)`


## Fire a Google Analytics event when a Popup is opened

`neodigmSodaPop.setOnAfterOpen( ()=>{ga('send', 'event', 'Video', 'play', 'cats.mp4');} )`

## Automatically open a popup when the URI contains the name of a popup

`setTimeout(()=>{  //  autoOpen if in query string
    let autoOpenParm = new URLSearchParams( document.location.search )
    autoOpenParm = autoOpenParm.get("autoOpen")
    if( autoOpenParm && neodigmSodaPop ) {  // Callback by nameing convention
        if (typeof window[autoOpenParm] === "function") neodigmSodaPop.setOnAfterOpen( window[autoOpenParm] )
        neodigmSodaPop.autoOpen( autoOpenParm )
    }
},876)`
