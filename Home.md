// Function to find the Servicers under the same Enterprise as the selected Client
function getServicersForSelectedClient(tree, selectedClient) {
    let selectedEnterprise = null;

    // Traverse the tree to find the enterprise that contains the selected client
    function findEnterpriseContainingClient(node) {
        if (node.children) {
            for (let child of node.children) {
                if (child.nodeType === 'Client' && child.name === selectedClient.name) {
                    // We've found the client, return the parent enterprise (current node)
                    return node;
                }
                // Recursively check the children
                const foundEnterprise = findEnterpriseContainingClient(child);
                if (foundEnterprise) return foundEnterprise;
            }
        }
        return null;
    }

    // Traverse the tree to find the matching enterprise
    for (let enterprise of tree) {
        if (enterprise.nodeType === 'Enterprise') {
            selectedEnterprise = findEnterpriseContainingClient(enterprise);
            if (selectedEnterprise) break;
        }
    }

    // Now we need to collect all servicers under the found enterprise
    let servicers = [];
    if (selectedEnterprise) {
        function findServicers(node) {
            if (node.nodeType === 'Servicer') {
                servicers.push(node);
            }
            if (node.children) {
                for (let child of node.children) {
                    findServicers(child);
                }
            }
        }
        findServicers(selectedEnterprise); // Start collecting servicers
    }

    return servicers;
}

// Example tree structure
const treeData = [
    {
        nodeType: 'Enterprise',
        name: 'Enterprise 1',
        children: [
            {
                nodeType: 'Servicer',
                name: 'Servicer 1',
                children: [
                    {
                        nodeType: 'Agent',
                        name: 'Agent 1',
                        children: [
                            {
                                nodeType: 'Client',
                                name: 'Client A',
                                children: [
                                    {
                                        nodeType: 'Location',
                                        name: 'Location 1',
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                nodeType: 'Servicer',
                name: 'Servicer 2',
                children: [
                    {
                        nodeType: 'Agent',
                        name: 'Agent 2',
                        children: [
                            {
                                nodeType: 'Client',
                                name: 'Client B',
                                children: [
                                    {
                                        nodeType: 'Location',
                                        name: 'Location 2',
                                    }
                                ]
                            }
                        ]
                    }
                ]
            }
        ]
    },
    {
        nodeType: 'Enterprise',
        name: 'Enterprise 2',
        children: [
            {
                nodeType: 'Servicer',
                name: 'Servicer 3',
                children: [
                    {
                        nodeType: 'Agent',
                        name: 'Agent 3',
                        children: [
                            {
                                nodeType: 'Client',
                                name: 'Client C',
                                children: [
                                    {
                                        nodeType: 'Location',
                                        name: 'Location 3',
                                    }
                                ]
                            }
                        ]
                    }
                ]
            }
        ]
    }
];

// Selected client node
const selectedClientNode = { nodeType: 'Client', name: 'Client A' };

// Get all servicers for the selected client
const servicers = getServicersForSelectedClient(treeData, selectedClientNode);

console.log(servicers); // Output will be all the servicers under the same enterprise as Client A
