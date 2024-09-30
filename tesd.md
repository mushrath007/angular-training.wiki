$scope.treeOptions = {
    beforeDrop: function(event) {
        var draggedNode = event.source.nodeScope.$modelValue; // Node being dragged
        var targetNode = event.dest.nodeScope ? event.dest.nodeScope.$modelValue : null; // Target node

        // Reset moveInfo for all nodes
        $scope.fxModuleService.servicerNodesForClient.forEach(function(client) {
            client.moveInfo = null;
            client.children.forEach(function(location) {
                location.moveInfo = null;
            });
        });

        // Set moveInfo for the dragged node
        draggedNode.moveInfo = {
            from: event.source.nodeScope.$parentNodeScope.$modelValue.name, // Source client name
            to: targetNode ? targetNode.name : 'Root' // Target client name or root
        };

        // Set moveInfo for the target node
        if (targetNode) {
            targetNode.moveInfo = {
                from: event.source.nodeScope.$parentNodeScope.$modelValue.name, // Source client name
                to: targetNode.name // Target client name
            };
        }

        console.log('Moved from:', draggedNode.moveInfo.from, 'to:', draggedNode.moveInfo.to);
    }
};





<div id="tree-root" ui-tree="$root.treeOptions" data-nodrop-enabled="false">
    <ol ui-tree-nodes ng-model="fxModuleService.servicerNodesForClient">
        <li ng-repeat="clientNode in fxModuleService.servicerNodesForClient" ui-tree-node>
            <div ui-tree-handle>
                <span ng-bind="clientNode.name"></span>
                <span ng-if="clientNode.moveInfo" class="move-info">
                    (Moved from: {{ clientNode.moveInfo.from }} to: {{ clientNode.moveInfo.to }})
                </span>
            </div>
            <ol ui-tree-nodes ng-model="clientNode.children">
                <li ng-repeat="innerNode in clientNode.children" ui-tree-node>
                    <div ui-tree-handle>
                        <span ng-bind="innerNode.name"></span>
                        <span ng-if="innerNode.moveInfo" class="move-info">
                            (Moved from: {{ innerNode.moveInfo.from }} to: {{ innerNode.moveInfo.to }})
                        </span>
                    </div>
                </li>
            </ol>
        </li>
    </ol>
</div>







==========


$scope.treeOptions = {
    beforeDrop: function(event) {
        var draggedNode = event.source.nodeScope.$modelValue; // Node being dragged
        var targetNode = event.dest.nodeScope ? event.dest.nodeScope.$modelValue : null; // Target node

        // Create a new move record
        var moveRecord = {
            from: event.source.nodeScope.$parentNodeScope.$modelValue.name, // Source client name
            to: targetNode ? targetNode.name : 'Root' // Target client name or root
        };

        // Push the move record to the dragged node's moveInfo
        draggedNode.moveInfo.push(moveRecord);

        // Push the move record to the target node's moveInfo if it exists
        if (targetNode) {
            targetNode.moveInfo.push(moveRecord);
        }

        console.log('Moved from:', moveRecord.from, 'to:', moveRecord.to);
    }
};

<div id="tree-root" ui-tree="$root.treeOptions" data-nodrop-enabled="false">
    <ol ui-tree-nodes ng-model="fxModuleService.servicerNodesForClient">
        <li ng-repeat="clientNode in fxModuleService.servicerNodesForClient" ui-tree-node>
            <div ui-tree-handle>
                <span ng-bind="clientNode.name"></span>
                <span ng-if="clientNode.moveInfo.length > 0" class="move-info">
                    <br />
                    Moved History:
                    <ul>
                        <li ng-repeat="move in clientNode.moveInfo">
                            (Moved from: {{ move.from }} to: {{ move.to }})
                        </li>
                    </ul>
                </span>
            </div>
            <ol ui-tree-nodes ng-model="clientNode.children">
                <li ng-repeat="innerNode in clientNode.children" ui-tree-node>
                    <div ui-tree-handle>
                        <span ng-bind="innerNode.name"></span>
                        <span ng-if="innerNode.moveInfo.length > 0" class="move-info">
                            <br />
                            Moved History:
                            <ul>
                                <li ng-repeat="move in innerNode.moveInfo">
                                    (Moved from: {{ move.from }} to: {{ move.to }})
                                </li>
                            </ul>
                        </span>
                    </div>
                </li>
            </ol>
        </li>
    </ol>
</div>
