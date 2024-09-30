<div id="tree-root" ui-tree="$root.treeOptions" data-nodrop-enabled="true">
    <ol ui-tree-nodes ng-model="fxModuleService.servicerNodesForClient">
        <!-- Top-Level Nodes (Clients) -->
        <li ng-repeat="clientNode in fxModuleService.servicerNodesForClient" ui-tree-node data-type="top-level">
            <div ui-tree-handle data-nodrop-enabled="true" data-nodrag>
                <!-- Toggle Button for Expanding/Collapsing -->
                <a class="btn btn-success btn-xs" ng-if="clientNode.children && clientNode.children.length > 0" 
                   ng-click="toggleNode(clientNode)">
                    <span class="fa" ng-class="{'fa-plus': clientNode.collapsed, 'fa-minus': !clientNode.collapsed}"></span>
                </a>
                <span ng-bind="clientNode.name"></span>
                <span>-</span>
                <span ng-bind="clientNode.nodeType"></span>
            </div>

            <!-- Child Nodes -->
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
                        <!-- Placeholder for empty child nodes -->
                        <li ui-tree-empty ng-if="innerNode.children.length === 0" class="placeholder">
                            Drop here to add sub-children
                        </li>
                    </ol>
                </li>
            </ol>
        </li>
    </ol>
</div>

/* Placeholder for empty lists */
.placeholder {
    padding: 10px;
    background-color: #f0f0f0;
    border: 1px dashed #ccc;
    text-align: center;
    color: #999;
    font-style: italic;
}

/* Placeholder when a user is dragging over */
.placeholder.ui-tree-placeholder {
    background-color: #e0ffe0;
    border-color: #99cc99;
    color: #006600;
}
