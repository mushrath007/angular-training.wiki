// Function to find 'Servicer' nodes for the selected location using an iterative approach
function getServicerNodesIterative(rootNode, selectedLocation) {
    let servicers = [];
    let stack = [rootNode]; // Initialize the stack with the root node

    while (stack.length > 0) {
        let currentNode = stack.pop(); // Get the node to process

        if (currentNode.nodeType === 'Servicer' && currentNode.children) {
            // Check if any of the children match the selected location
            const hasSelectedLocation = currentNode.children.some(child => child.name === selectedLocation);
            if (hasSelectedLocation) {
                servicers.push(currentNode);
            }
        }

        // Add the current node's children to the stack to process them next
        if (currentNode.children && currentNode.children.length > 0) {
            stack.push(...currentNode.children);
        }
    }

    return servicers;
}

// Sample data (from your tree structure)
const treeData = {
  //... (Your tree structure)
};

// Selected location
const selectedLocation = "Client AWS2"; // Example of a location

// Get Servicer nodes for the selected location
const servicerNodes = getServicerNodesIterative(treeData, selectedLocation);

console.log(servicerNodes);
