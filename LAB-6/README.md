Experiment 6 — Write, Reconcile and Deploy the Website Operator
Objective
Extend the basic Website controller so it creates and maintains a ConfigMap, Deployment, and Service for each Website custom resource. Test reconciliation and self-healing, build the operator image, deploy it inside Kubernetes, verify RBAC permissions, and clean up.
Environment
- Ubuntu on WSL2
- Docker Desktop
- kind cluster: klu
- kubectl context: kind-klu
- Project directory: ~/website-operator
- Operator image: website-operator:v0.1
Controller behavior
The updated controller reconciles these child resources for a Website:
1. ConfigMap — stores the website HTML.
2. Deployment — runs the website Pods and follows the requested replica count.
3. Service — exposes the website on port 80.
The resources are owned by the Website custom resource. Deleting the Website allows Kubernetes garbage collection to remove its owned resources.
Main files and resources
- internal/controller/website_controller.go — updated reconciliation logic.
- config/rbac/role.yaml — generated RBAC permissions.
- config/samples/web_v1alpha1_website.yaml — sample Website.
- website-operator:v0.1 — built container image.
- Namespace: website-operator-system.
- Controller Deployment: website-operator-controller-manager.
Procedure summary
1. Start Docker Desktop and verify the kind-klu cluster.
2. Copy the updated controller file into the project.
3. Generate RBAC/manifests using make manifests.
4. Run the operator locally with make run.
5. Verify that ConfigMap, Deployment, and Service are created.
6. Port-forward the Service and test the HTML response with curl.
7. Patch the Website message and replicas.
8. Delete or scale child resources and confirm that the controller restores the desired state.
9. Delete the Website and confirm its owned child resources are garbage-collected.
10. Build the operator image and load it into kind.
11. Deploy the operator into the cluster.
12. Recreate the Website and inspect operator logs.
13. Verify RBAC access and uninstall the operator.
Important commands
See [EXP6_Commands.txt](EXP6_Commands.txt) for the full step-by-step command record.

Build and load the image:
make docker-build IMG=website-operator:v0.1
kind load docker-image website-operator:v0.1 --name klu
Deploy the operator:
make deploy IMG=website-operator:v0.1
RBAC checks:
SA=system:serviceaccount:website-operator-system:website-operator-controller-manager
kubectl auth can-i create deployments --as=$SA -A
kubectl auth can-i delete nodes --as=$SA
Expected results:
- Creating Deployments: yes
- Deleting Nodes: no
Result
- The operator created home-html, Deployment home, and Service home.
- The website initially returned <h1>Welcome to KL University</h1>.
- After patching the Website message, the ConfigMap and served page updated to <h1>Exams start Monday</h1>.
- Changing the desired replica count to 3 caused the Deployment to scale to 3 Pods.
- Deleting the Deployment caused the operator to recreate it.
- Manually scaling the Deployment down to 1 caused the operator to restore 3 replicas.
- Deleting the Website removed its owned ConfigMap, Deployment, and Service.
- The operator image was built and loaded into all three kind nodes.
- The in-cluster operator Pod and Deployment reached 1/1 Running/Ready.
- RBAC checks returned yes for creating Deployments and no for deleting Nodes.
Cleanup and final verification
The Website resource and operator were removed using:
kubectl delete website home
make undeploy
Verified final state:
- website-operator-system namespace removed.
- websites.web.klu.edu CRD removed (NotFound).
- Website Operator Deployment and RBAC resources removed.
- Existing unrelated Deployment web-2601050119 remained 3/3 Ready.
- The ~/website-operator project folder was kept for the next experiment.
Notes
- Commands are written for Ubuntu/WSL Bash. A Windows .cmd batch file is not suitable for these Linux commands.
- Run commands individually and follow the terminal notes. make run and kubectl port-forward are long-running commands; stop them with Ctrl+C when instructed.
- The Windows download path used for the supplied controller file was /mnt/c/Users/easwa/Downloads/website_controller.go. Update that path if the file is stored elsewhere.