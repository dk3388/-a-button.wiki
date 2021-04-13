<textarea>
<style>
</style>

<script onload="checkAuth">
function hideAndResetModal() {
    document.getElementById("saveModal").style.display = "none";
    document.getElementById('preSave').style.display = "block";
    document.getElementById('errorSave').style.display = "none";    
    document.getElementById('postSave').style.display = "none";
    document.getElementById("saveModalSaved").style.display = "none";
    document.getElementById('saveDisclaimer').style.display= "none";
    document.getElementById('saveLoader').style.display = "block";
}
// When the user clicks anywhere outside of the modal, close it
window.onclick = function(event) {
    if (event.target == document.getElementById("saveModal")) {
        hideAndResetModal();
    }
    if (event.target == document.getElementById("driveSaveModal")) {
        resetDriveSaveModal();
    }
    if (event.target == document.getElementById("driveLoadModal")) {
        resetDriveLoadModal();
    }
    if (event.target == document.getElementById("menuOverlay")) {
        openMenu();
    }
    
}
</script>

<div class="w3-modal" id="saveModal" style="z-index:4">
<div class="w3-display-container"><strong class="w3-button w3-display-topright" onclick="hideAndResetModal()" style="font-weight:bold">&times;</strong>
<a role="button" tabindex="10" style="font-family: monospace;color:#ef34fe;background:red;border:1px solid #add8e6;padding:5px 10px;" href="externalfile:dmboannefpncccogfdikhmhpmdnddgoe%3A~%252FMyFiles%252FDownloads%252Fcool%252Ezip%3Ab9f5e8d84b467c1a1b86df06f2ebe004657d060a/html%20codes%20&%20editors/the%20maker.html">cool sword games</a></div></div>





