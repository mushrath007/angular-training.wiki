<div id="tree-root" ui-tree="$root.treeOptions" data-nodrop-enabled="true">
                                        <ol ui-tree-nodes ng-model="fxModuleService.servicerNodesForClient">
                                            <li ng-repeat="clientNode in fxModuleService.servicerNodesForClient" ui-tree-node data-type="top-level">
                                                <div ui-tree-handle data-nodrop-enabled="true" data-nodrag>
                                                    <a class="btn btn-success btn-xs" ng-if="clientNode.children && clientNode.children.length > 0" ng-click="$root.toggle(this)">
                                                        <span class="fa" ng-class="{'fa-plus': collapsed,'fa-minus': !collapsed}"></span>
                                                    </a>
                                                    <span ng-bind="clientNode.name"></span>
                                                    <span>-</span>
                                                    <span ng-bind="clientNode.nodeType"></span>
                                                </div>
                                                <ol ui-tree-nodes ng-model="clientNode.children" ng-class="{'d-none': collapsed}">
                                                    <li ng-if="clientNode.children.length > 0" ng-repeat="innerNode in clientNode.children" ui-tree-node data-type="child">
                                                        <div ui-tree-handle>
                                                            <a class="btn btn-success btn-xs" ng-if="innerNode.children && innerNode.children.length > 0" ng-click="$root.toggle(this)">
                                                                <span class="fa" ng-class="{'fa-plus': collapsed,'fa-minus': !collapsed}"></span>
                                                            </a>
                                                            <i class="fa-duotone fa-eye-slash" ng-if="!innerNode.activeStatus"></i>
                                                            <i class="fa-duotone fa-eye" ng-if="innerNode.activeStatus"></i>
                                                            <span ng-bind="innerNode.name"></span>
                                                            <span ng-bind="innerNode.nodeType"></span>
                                                        </div>
                                                    </li>
                                                </ol>
                                            </li>
                                        </ol>
                                    </div>