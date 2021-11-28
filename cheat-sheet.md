# Neodigm 55 [Easy JavaScript Popups](https://thescottkrause.com/emerging_tech/neodigm55_ux_library/)
## Neodigm 55 Usage Cheat-sheet

> Neodigm 55 is an eclectic JavaScript UX micro-library. The lightweight components come together in a unique way that will make visiting your website playful and fun.

***
Open a new popup with JavaScript
***
`neodigmSodaPop.autoOpen('myPopup_id')`

Close a popup with JavaScript
***

`neodigmSodaPop.close()`

Shake the current popup with JavaScript
***

'neodigmSodaPop.shake()'

Open more than one popup in sequence in JavaScript
***

`<script>
function daisyChain( sId ){
    neodigmSodaPop.close();
    setTimeout(function(){
        neodigmSodaPop.autoOpen( sId )
    },600)
}
</script>`
