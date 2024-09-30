<div id="tree-root" ui-tree="treeOptions" data-nodrop-enabled="false">
    <ol ui-tree-nodes ng-model="fxModuleService.servicerNodesForClient">
        <!-- Top-Level Nodes (Agents) -->
        <li ng-repeat="clientNode in fxModuleService.servicerNodesForClient" ui-tree-node data-type="top-level">
            <div ui-tree-handle class="tree-node" tree-node-content>
                <!-- Toggle Button for Expanding/Collapsing -->
                <a class="btn btn-success btn-xs" data-nodrag ng-if="clientNode.children && clientNode.children.length > 0"
                   ng-click="toggleNode(clientNode)">
                    <span class="fa" ng-class="{'fa-plus': clientNode.collapsed, 'fa-minus': !clientNode.collapsed}"></span>
                </a>
                <span ng-bind="clientNode.name"></span>
                <span>-</span>
                <span ng-bind="clientNode.nodeType"></span>
            </div>

            <!-- Child Nodes (Clients under Agents) -->
            <ol ui-tree-nodes ng-model="clientNode.children" ng-class="{'d-none': clientNode.collapsed}">
                <!-- Placeholder: Displays if there are no children -->
                <li ui-tree-empty ng-if="clientNode.children.length === 0" class="placeholder">
                    Drop here to add children
                </li>

                <li ng-if="clientNode.children.length > 0" ng-repeat="innerNode in clientNode.children" ui-tree-node data-type="child">
                    <div ui-tree-handle>
                        <!-- Toggle Button for Expanding/Collapsing Child Nodes -->
                        <a class="btn btn-success btn-xs" ng-if="innerNode.children && innerNode.children.length > 0"
                           ng-click="toggleNode(innerNode)">
                            <span class="fa" ng-class="{'fa-plus': innerNode.collapsed, 'fa-minus': !innerNode.collapsed}"></span>
                        </a>

                        <!-- Active/Inactive Status Icons -->
                        <i class="fa-duotone fa-eye-slash" ng-if="!innerNode.activeStatus"></i>
                        <i class="fa-duotone fa-eye" ng-if="innerNode.activeStatus"></i>

                        <!-- Display Node Details -->
                        <span ng-bind="innerNode.name"></span>
                        <span ng-bind="innerNode.nodeType"></span>
                    </div>

                    <!-- Subchildren -->
                    <ol ui-tree-nodes ng-model="innerNode.children" ng-class="{'d-none': innerNode.collapsed}">
                        <li ng-if="innerNode.children.length > 0" ng-repeat="subNode in innerNode.children" ui-tree-node>
                            <div ui-tree-handle>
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


$scope.treeOptions = {
    beforeDrop: function(event) {
        var sourceNode = event.source.nodeScope.$modelValue;
        var destNodes = event.dest.nodesScope.$modelValue;

        // Allow dropping only under nodes with type 'agent'
        if (destNodes && destNodes.length > 0) {
            var destParentNode = event.dest.nodesScope.$parent.$modelValue;

            // Restrict clientNode (client type) to only be dropped under 'agent' nodes
            if (sourceNode.nodeType === 'client' && (!destParentNode || destParentNode.nodeType !== 'agent')) {
                return false;  // Reject the drop
            }
        }
        return true; // Allow the drop
    }
};

.placeholder {
    border: 1px dashed #999;
    padding: 10px;
    text-align: center;
    color: #777;
    background-color: #f9f9f9;
    margin: 5px 0;
}

.placeholder:hover {
    background-color: #e9e9e9;
    border-color: #555;
}

.placeholder-text {
    font-style: italic;
}
