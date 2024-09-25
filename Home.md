// Function to find the servicers under the same enterprise as the selected client
function getServicersForSelectedClient(tree, selectedClient) {
    let selectedEnterprise = null;

    // Function to find the enterprise containing the selected client
    function findEnterpriseContainingClient(node) {
        if (node.nodeType === 'Enterprise') {
            // Traverse the enterprise's children to find the client
            for (let servicer of node.children) {
                if (servicer.nodeType === 'Servicer') {
                    for (let agent of servicer.children) {
                        if (agent.nodeType === 'Agent') {
                            for (let client of agent.children) {
                                if (client.nodeType === 'Client' && client.name === selectedClient.name) {
                                    // We've found the client, return the current enterprise (node)
                                    return node;
                                }
                            }
                        }
                    }
                }
            }
        }
        return null;
    }

    // Traverse the tree to find the matching enterprise
    for (let enterprise of tree) {
        selectedEnterprise = findEnterpriseContainingClient(enterprise);
        if (selectedEnterprise) break;
    }

    // Now we need to collect all servicers under the found enterprise
    let servicers = [];
    if (selectedEnterprise) {
        for (let servicer of selectedEnterprise.children) {
            if (servicer.nodeType === 'Servicer') {
                servicers.push(servicer);
            }
        }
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
                        children:
