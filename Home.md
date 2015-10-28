Welcome to the GamifiveSDK wiki!
<div class="container">

<!--
    <div id="filter-panel" class="filter-panel">
        <div class="panel panel-default">
          <div class="panel-heading">
            <a href="https://buongiorno.atlassian.net/secure/CreateIssue!default.jspa">
              <button type="button" class="btn btn-primary" href="">Open an Issue</button>
            </a>
          </div>
      </div>
    </div>
-->
  <script type="text/javascript" src="https://buongiorno.atlassian.net/s/54439752c8fda35973c5f6983034be97-T/en_US-qcixes/65001/33/1.4.25/_/download/batch/com.atlassian.jira.collector.plugin.jira-issue-collector-plugin:issuecollector/com.atlassian.jira.collector.plugin.jira-issue-collector-plugin:issuecollector.js?locale=en-US&amp;collectorId=77fd37e1"></script>
    <script type="text/javascript">window.ATL_JQ_PAGE_PROPS =  {
	"triggerFunction": function(showCollectorDialog) {
		//Requires that jQuery is available! 
		jQuery("#openIssue").click(function(e) {
			e.preventDefault();
			showCollectorDialog();
		});
	}};</script>
    <div id="filter-panel" class="filter-panel">
        <div class="panel panel-default">
          <div class="panel-heading">
              <button type="button" class="btn btn-primary" id="openIssue" onclick="triggerFunction()">Open an Issue</button>
              <img id="logoAtlassian" src="/utility/employees/JIRA.png" alt="">
          </div>
      </div>
    </div>
   