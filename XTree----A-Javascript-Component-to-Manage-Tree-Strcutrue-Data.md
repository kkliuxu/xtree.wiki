# XTree - A Javascript Component to Manage Directory Tree Strcuture

XTree is an easy to use component for web developer to manage the directory tree structure.

Download the zip file and include xtree.js and xtree.css, then everything should work. no extra library is required.

XTree Build Method for Developer to use:

   <strong>1) initialize the xtreeNode</strong>. 
	   <br/>there are two ways.<code> new xtreeNode("node title", selected or not, <unique id>) </code>
       <br/>1.1) without node id -> <code> new xtreeNode("Sports", false); </code>
       <br/>1.2) with node id -> <code>new xtreeNode("Sports", false, "uniqueId"); </code>

   <strong>2) load data and add nodes:</strong><br/>
		<code>var request = {url:"http://www.google.com",method:"GET",data:null,header:null};</code><br/>
		<code>  tree.loadNodes(request,function(data,success){</code><br/>
		<code>	var nodes = new Array();</code><br/>
		<code>	nodes[0] = new xtreeNode("Sports", false);</code><br/>
		<code>	nodes[1] = new xtreeNode("Food", true);</code><br/>
		<code>	nodes[2] = new xtreeNode("Travel", false);</code><br/>
		<code>	tree.addNodesForNode(null,nodes);</code><br/>
		<code>});</code><br/>
	
   <strong>3) listen the node click event</strong><br/>
    it is different from selected. this just show the node is clicked<br/>
   	<code>tree.didClickedNode = function(node,expanded){</code><br/>
	<code>	if(expanded){alert('expanded' + node.htmlTitle);}</code><br/>
	<code>	else{alert('collapsed' + node.htmlTitle);}</code><br/>
	<code>};</code><br/>
	
   <strong>4) listen the node is selected or not</strong><br/>
    it is different from click.<br/>
   	<code>tree.didSelectedNode = function(node, checked){</code><br/>
	<code>	if(checked){alert('checked' + node.htmlTitle);}</code><br/>
	<code>	else{alert('no-checked' + node.htmlTitle);}</code><br/>
	<code>};</code><br/>
	
   <strong>5) get all selected xtreeNode</strong><br/>
    <code>for(var index in tree.cachedSelectedNodes){</code><br/>
    		<code>alert(tree.cachedSelectedNodes[index]);</code><br/>
    <code>}</code><br/>
    
   <strong>6) if a node is loading the, we can change the icon state.</strong><br/>
    there are 3 states for the node (EXPANDED,COLLAPSED,BUSY,LEAF) when loading data and try to prepare the nodes, we can call BUSY. and after the data come back, then call EXPANDED or COLLAPSED to restore the state
      LEAF is the last node of the tree.<br/>
   	<code>tree.didClickedNode = function(node,expanding){</code><br/>
		<code>if(expanding){</code><br/>
			<code>alert('expanding' + node.htmlTitle);</code><br/>
			<code>tree.changeNodeIconState(node, XTREE_NODE_STATE.BUSY);</code><br/>
		<code>}</code><br/>
		<code>else{alert('collapsing' + node.htmlTitle);}</code><br/>
	<code>};</code><br/>
	
	<strong>7) hide and show children nodes from parent nodes</strong><br/>
	<code>tree.hideChildNodesFromParentNode(parentNodeId);</code><br/>
	<code>tree.showChildNodesFromParentNode(parentNodeId);</code><br/>
	
	