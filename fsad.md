<div id="tree-root" ui-tree="$root.treeOptions" data-nodrop-enabled="false">
    <ol ui-tree-nodes ng-model="fxModuleService.servicerNodesForClient">
        <!-- Top-Level Nodes (Clients) -->
        <li ng-repeat="clientNode in fxModuleService.servicerNodesForClient" ui-tree-node data-type="top-level">
            <div ui-tree-handle class="tree-node" tree-node-content>
                <!-- Toggle Button for Expanding/Collapsing -->
                <a class="btn btn-success btn-xs" data-nodrag ng-if="clientNode.children && clientNode.children.length > 0"
                   ng-click="toggleNode(clientNode)">
                    <span class="fa" ng-class="{'fa-plus': clientNode.collapsed, 'fa-minus': !clientNode.collapsed}"></span>
                </a>
                <!-- Display Node Number and Name -->
                <span>#{{clientNode.nodeNumber}}: </span>
                <span ng-bind="clientNode.name"></span>
                <span>-</span>
                <span ng-bind="clientNode.nodeType"></span>
            </div>

            <!-- Child Nodes -->
            <ol ui-tree-nodes ng-model="clientNode.children" ng-class="{'d-none': clientNode.collapsed}">
                <li ng-if="clientNode.children.length === 0" class="placeholder">
                    Drop here to add children
                </li>

                <li ng-if="clientNode.children.length > 0" ng-repeat="innerNode in clientNode.children" ui-tree-node data-type="child">
                    <div ui-tree-handle>
                        <a class="btn btn-success btn-xs" ng-if="innerNode.children && innerNode.children.length > 0"
                           ng-click="toggleNode(innerNode)">
                            <span class="fa" ng-class="{'fa-plus': innerNode.collapsed, 'fa-minus': !innerNode.collapsed}"></span>
                        </a>

                        <!-- Node Number, Name, and Status -->
                        <span>#{{innerNode.nodeNumber}}: </span>
                        <i class="fa-duotone fa-eye-slash" ng-if="!innerNode.activeStatus"></i>
                        <i class="fa-duotone fa-eye" ng-if="innerNode.activeStatus"></i>
                        <span ng-bind="innerNode.name"></span>
                        <span ng-bind="innerNode.nodeType"></span>
                    </div>

                    <!-- Subchildren -->
                    <ol ui-tree-nodes ng-model="innerNode.children" ng-class="{'d-none': innerNode.collapsed}">
                        <li ng-if="innerNode.children.length > 0" ng-repeat="subNode in innerNode.children" ui-tree-node>
                            <div ui-tree-handle>
                                <span>#{{subNode.nodeNumber}}: </span>
                                <span ng-bind="subNode.name"></span>
                                <span ng-bind="subNode.nodeType"></span>
                            </div>
                        </li>
                    </ol>
                </li>
            </ol>
        </li>
    </ol>
</div>



$scope.moveInfo = [];

// Add beforeDrop and update callbacks
$scope.treeOptions = {
    beforeDrop: function(event) {
        // Capture the source node and parent before the drop
        var sourceNode = event.source.nodeScope.$modelValue;
        var destNode = event.dest.nodesScope.$nodeScope ? event.dest.nodesScope.$nodeScope.$modelValue : null;

        if (destNode) {
            // Save the info (persist this in the array)
            $scope.moveInfo.push({
                fromNode: sourceNode.nodeNumber,
                toNode: destNode.nodeNumber
            });
        }
    }
};

// Assign node numbers
function assignNodeNumbers(nodes, startIndex) {
    nodes.forEach((node, index) => {
        node.nodeNumber = startIndex + index;
        if (node.children && node.children.length) {
            assignNodeNumbers(node.children, startIndex + index + 1);
        }
    });
}

// Initialize node numbers
assignNodeNumbers($scope.fxModuleService.servicerNodesForClient, 1);

// Function to display move info (for UI purpose)
$scope.displayMoveInfo = function() {
    return $scope.moveInfo.map(info => `Moved from #${info.fromNode} to #${info.toNode}`).join(', ');
};
