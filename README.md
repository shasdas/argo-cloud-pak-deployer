
### Authors:
* Shaswata Das

# Demo First
If you've ever encountered challenges while deploying IBM CP4 software, you might find this video quite helpful. Enjoy!
	
[![Watch the Demo](assets/demo-thumbnail.png)](<video controls src="https://stshas.blob.core.windows.net/public-demo/Adobe%20Express%20-%20cp4d-deployer-argocd%20(1).mp4" title="./assets/cp4d-deployer-argocd.mp4"></video>)

> 💡 **Note:** Due to high-quality streaming, this video may take 10-15 seconds to begin playback after clicking the play button. Please be patient while it buffers.

# Table of Contents
<!-- vscode-markdown-toc -->

1. [Purpose](#Purpose)
2. [Scope](#Scope)
3. [Prerequisites](#Prerequisites)
4. [ Deployment Steps](#DeploymentSteps)
5. [Conclusion](#Conclusion)

<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->

##  1. <a name='Purpose'></a>Purpose
 The purpose of this repository is to simplify CP4D deployment and successive alterations using <b> Ansible automation and ArgoCD deployment </b>. This solution helps simplifying the CP4D  deployment in such a manner that, the team that deals with this process after the setup is done, doesn't need any in depth experience of underlying OpenShift platform and no need to deal with the complexities around installation and subsequent modifications of any of the cartridges of CP4D.  Team may invest their time and focus on the application sides of CP4D and can introduces additional components of CP4D by changing a simple configuration, rests would be taken care by ArgoCD pipeline and ansible automation running inside OpenShift job.

  Deployment approach follows automation using Ansible and OpenShift gitops to deliver CP4D software. Automation of installation of CP4D leverages IBM's [Cloud Pak Deployer](https://github.com/IBM/cloud-pak-deployer), an open-source software available in public GitHub.


##  2. <a name='Scope'></a>Scope
 This article covers the following tasks:

* Steps to install IBM Cloud Pak for Data (CP4D) on ROKS cluster.
* Installation of the IBM Common Services and IBM Cloud Pak for Data.
* Automating Installation of CP4D (version 4.6) using Cloud Pak Deployer
* Deploy CP4D through Argo CD 
* Accessing the CP4D web console.

#### Out of Scope:
* OpenShift cluster setup and configuration. (Day-1 ops related to OCP)
* Capacity planning of OCP nodes to host CP4D.
* Installation of OpenShift Data Foundation.
* IBM Cloud Pak for Data platform features and capabilities beyond the installation process.


##


##  3. <a name='Prerequisites'></a>Prerequisites
 Before using this runbook, ensure the following:

* Ensure you have a running OpenShift cluster (ROKS). CP4D requires a compatible version of OpenShift. 
* Make sure you have the necessary permissions to install operators and create projects on OpenShift.
* Make Sure OpenShift Data Foundation is installed on the OpenShift cluster.
* Obtain the required entitlement key and access to the IBM Cloud Pak for Data installation files from IBM.


##  4. <a name='DeploymentSteps'></a> Deployment Steps
Deployment approach of CP4D follows ansible automation and IBM's [Cloud Pak Deployer](https://github.com/IBM/cloud-pak-deployer), a open-source software available in public GitHub. The intention of the Cloud Pak Deployer is to simplify the initial installation and also continuous management of OpenShift and the Cloud Paks on top of that, driven by automation. It would help deploying Cloud Pak for Data, Cloud Pak for Integration and other cloud pak software. This deployer fully automate the deployment of Cloud Paks on IBM Cloud based on a configuration that is kept in a Git repository. As additional needs for the deployed environment surface, the configuration is changed, committed, approved and then changes are deployed without destroying the current environment, and this is achieved adopting OpenShift gitops using Argo CD.
Cloud Pak Deployer has been designed with the following key principles in mind:


![image](./assets/deployment_steps.png)

Every deployment starts with a set of configuration files which define the infrastructure, OpenShift cluster and Cloud Pak to be installed. The Cloud Pak Deployer reads the configuration from the specified directory, and secrets which are created as OpenShift secrets and does whatever it needs to do to reach the desired end state. 
Here is the pictorial representation of the overview of deployment process - a series of predefined stages (automated and orchrestated using Ansible) are followed to arrive at the desired end state.

![image](./assets/deployment_steps_2.png)

One can make changes to the config and push it to the repo and re-run the deployer to reach the new desired end state. For example, if someone choose to add another cartridge (service) to Cloud Pak for Data deployment, the state of that cartridge need to be modified and re-run the deployer; this applies to other Cloud Paks too.
Cloud Pak Deployer supports various public and private cloud infrastructures and can cater following infrastructures:
* <b>Existing OpenShift</B>
* IBM Cloud
* AWS - ROSA
* AWS - Self-managed
* Azure - ARO
* vSphere

This doc focuses on <b>Existing OpenShift</b> (assuming that OCP is provisioned through IBM Satellite as ROKS cluster on Azure). When running the Cloud Pak Deployer on an existing OpenShift cluster, the following is assumed:
* The OpenShift cluster is up and running with sufficient compute nodes
* The appropriate storage class(es) have been pre-created
* OpenShift image registry is configured to push images upon build
* Have have cluster administrator permissions to OpenShift

This deployment approach targets existing OpenShift and considers running the deployer from inside OpenShift as a job, triggered due to configuration changes pushed on git repository.

1. Cloud Pak Deployer's Ansible playbooks run from inside a container, thus the first step is to build a container image and push it to OpenShift registry. Here are the steps to be followed to define build config in OpenShift to run build and push the image to the OCP registry.

    * Fork the Cloud Pak Git Repo
        * Go to the [Cloud Pak Deployer](https://github.com/IBM/cloud-pak-deployer) public GitHub repo and fork it to the private GitHub, refer the screenshot below

            ![image](./assets/ibm_cloud_pack_repo.png)

        * In case of other types of git repository (such as Azure Git), clone/download the latest stable release from the above mentioned github repo, and push it to the repo is going to be used.

   * Prepare the deployer project
    Login to OpenShift as cluster admin using oc CLI and run the following commands
        
        * ```
            oc new-project cloud-pak-deployer 

            oc project cloud-pak-deployer
            oc create serviceaccount cloud-pak-deployer-sa
            oc adm policy add-scc-to-user privileged -z cloud-pak-deployer-sa
            oc adm policy add-cluster-role-to-user cluster-admin -z cloud-pak-deployer-sa
        ```
        * Alternatively, declarative yaml of the above resources could be kept in config repo of the argo, discussed later.
    * Create Image Stream
        * Apply the yaml below either from OpenShift web console or using cli
        ```
            apiVersion: image.openshift.io/v1
            kind: ImageStream
            metadata:
              name: cloud-pak-deployer
              namespace: cloud-pak-deployer
            spec:
              lookupPolicy:
                local: true
        ```
    * Create secret with private git repo credential/ssh and link it to 'builder' service account
       * Create a secret at namespace 'cloud-pak-deployer' to enable connectivity of the private repo. Refer this [doc](https://cloud.ibm.com/docs/satellite?topic=satellite-satcon-manage-gitops&interface=ui#create-satconfig-private-secret)
       * Link the secret (created in step above) to 'builder' service account executing the command below 
         ```
          oc secrets link --for=pull builder <secret-name>
         ```
    * Create Build Config
       * Apply the yaml below after the replacing the place holders either from OpenShift web console or using cli
       ```
        kind: BuildConfig
        apiVersion: build.openshift.io/v1
        metadata:
          name: cloud-pak-deployer-build-cnfig
          namespace: cloud-pak-deployer
        spec:
          serviceAccount: builder
          source:
            type: Git
            git:
              uri: '<<replace with the git url endpoint>>'
              ref: <<replace this with the branch name>>
            contextDir: <<replace this with the folder containing the code with respect to root directory>>
          strategy:
            type: Docker
            dockerStrategy: {}
          output:
            to:
              kind: ImageStreamTag
              name: 'cloud-pak-deployer:latest'
          triggeredBy:
            - message: Manually triggered
       ```

    * Run Build
      
      ![image](./assets/run_build.png)
      
      Optionally build trigger could be created to trigger the build automatically (but this is just one time build of the source code published by cloud pak deployer team - manual trigger should be fine)
       
    * Validate Image Stream
       Image Stream (created in earlier step) history will appear after the build is successful, as shown in screen shot below

        ![image](./assets/run_build_2.png)

    * Run Cloud Pak Deployer through Argo CD 
      As the cloud pak deployer depends on the configuration and it brings the current state in sync to thedesired state (defined in config), Argo fits well in this scenario and it simplifies the deployment.
      Here is the Argo CD based architecture of the CP4D deplyment using the deployer:


      ![cloud-pak-deployer-argo](./assets/argo_deployment.png)

      <br>

      The solution above simplifies the deployment process up to a great extent, installing/uninstalling of cp4d and its cartidges is just a matter of updating a config file and push to git repo, rests are taken care by argo's sync mechanism.
      Following steps have to be followed for implementing the argo solution:
        * Install 'Red Hat OpenShift GitOps' (Argo) operator from OpenShift's Operator Hub
          * As cluster admin install this operator using default selection, optionally this could be installed in namespace scope
          <br>
        ![image](./assets/argo_deployment_2.png)
          <br>
        * Create a namespace to provision Argo Server
           * ```
                oc new-project argocd 
             ``` 
        * Create argo server
            * apply the yaml defintion given below, to create the argo instance
            ```
            apiVersion: argoproj.io/v1alpha1
            kind: ArgoCD
            metadata:
              name: cloud-pak-deployer-gitops
              namespace: argocd
            spec:
              server:
                autoscale:
                  enabled: false
                grpc:
                  ingress:
                    enabled: false
                ingress:
                  enabled: false
                resources:
                  limits:
                    cpu: 500m
                    memory: 256Mi
                  requests:
                    cpu: 125m
                    memory: 128Mi
                route:
                  enabled: true
                service:
                  type: ''
              grafana:
                enabled: false
                ingress:
                  enabled: false
                resources:
                  limits:
                    cpu: 500m
                    memory: 256Mi
                  requests:
                    cpu: 250m
                    memory: 128Mi
                route:
                  enabled: false
              monitoring:
                enabled: false
              notifications:
                enabled: false
              prometheus:
                enabled: false
                ingress:
                  enabled: false
                route:
                  enabled: false
              initialSSHKnownHosts: {}
              sso:
                dex:
                  openShiftOAuth: true
                  resources:
                    limits:
                      cpu: 500m
                      memory: 256Mi
                    requests:
                      cpu: 250m
                      memory: 128Mi
                provider: dex
              applicationSet:
                resources:
                  limits:
                    cpu: '2'
                    memory: 1Gi
                  requests:
                    cpu: 250m
                    memory: 512Mi
                webhookServer:
                  ingress:
                    enabled: false
                  route:
                    enabled: false
              rbac:
                policy: |
                  g, system:cluster-admins, role:admin
                  g, cluster-admins, role:admin
                scopes: '[groups]'
              repo:
                resources:
                  limits:
                    cpu: '1'
                    memory: 1Gi
                  requests:
                    cpu: 250m
                    memory: 256Mi
              resourceExclusions: |
                - apiGroups:
                  - tekton.dev
                  clusters:
                  - '*'
                  kinds:
                  - TaskRun
                  - PipelineRun
              ha:
                enabled: false
                resources:
                  limits:
                    cpu: 500m
                    memory: 256Mi
                  requests:
                    cpu: 250m
                    memory: 128Mi
              tls:
                ca: {}
              redis:
                resources:
                  limits:
                    cpu: 500m
                    memory: 256Mi
                  requests:
                    cpu: 250m
                    memory: 128Mi
              controller:
                processors: {}
                resources:
                  limits:
                    cpu: '2'
                    memory: 2Gi
                  requests:
                    cpu: 250m
                    memory: 1Gi
                sharding: {}

            ```

            * Install argocd cli following this [article](https://argo-cd.readthedocs.io/en/stable/cli_installation/)
            * Execute the command given below, from the terminal to get the route url of the argo server instance
            ```
              oc get routes -n argocd | grep argocd-gitops-server | awk '{print $2}'
            ```
            * Hold the route url in an env variable
            ```
              export ARGOCD_SERVER_URL=$(oc get routes -n argocd | grep argocd-gitops-server | awk '{print $2}')
            ```
            * Get the 'admin' credential to login to argocd UI, by executing the command below, from terminal. The command output will give the password for 'admin' user
            ```
              oc extract secret/argocd-gitops-cluster -n oargocd --to=-
            ```
            * Login to argocd server 
                * execute the command below from terminal
                  ```
                   argocd login $ARGOCD_SERVER_URL
                  ```
                * accept the self signed certificate by typing 'y' and the enter (in production tls cert from a cert authority should attached to the argocd server)
                * enter username as 'admin'
                * enter password (copy the secret value extracted following earlier step)
            * Login to ArgoCD UI
                * Go to "Networking > Routes" from OpenShift web console ('argocd' should be selected as namespace )
                * Click the route url of 'argocd-gitops-server' route.
                * Login as OpenShift User (sso is enabled)
                * Login as 'admin' - getting the password of admin user is explained in earlier steps
                * ArgoCD UI would look like similar to the screenshot below 
                <br>

            ![image](./assets/argo_deployment_3.png)


        * Create config git repo to hold expected state of the configuration CP4D instance
            * This repository is an example of config repository and the configuration are stored in [config.yaml](https://github.ibm.com/shaswda1/argo-cloud-pak-deployer/blob/main/config.yaml)
            * CP4D Cartridges could be added, removed, deleted by updating this configuration file, rests would be taken care by ArgoCD pipeline and ansible automation running inside OpenShift job.
            * This configuration file targets deployment to ROKS cluster where OpenShift Data Foundation (ODF) is configured as storage. However, the deployer can handle deployment on OpenShift on public cloud, vmware, on-premises etc.
        * Add the repo endpoint in IBM Satellite configuration
            * Steps are given under section 5.1 above
        * Add config git repo to argo cd server
            * Create PAT token / ssh to authenticate the config repo from argocd (in this context pat token is used)
            * Execute the command below to add the config repo to argocd server (token name and the token could be obtain form the step above)
            ```
              argocd repo add <<git end point url>> --username <<token name>> --password <<token>>
            ```
            * After successful execution of the step above, the repo will be listed in Argo UI, as shown below
            <br>
        ![image](./assets/argo_deployment_4.png)
            <br>
        * Create deployer job, to be hooked, post sync and push it to config repo 
        * Create Argo application
            * Push the argo-app.yaml, with the yaml content given below, to the config repo's root
              Replace the repoURL: field value with config git repo url
              ```
              apiVersion: argoproj.io/v1alpha1
              kind: Application
              metadata:
                name: cloud-pak-deployer-argo-app
                namespace: argocd
              spec:
                destination:
                  namespace: cp4d
                  server: https://kubernetes.default.svc
                project: default
                source:
                  path: app
                  repoURL: <<config repo url>>
                  targetRevision: main
                syncPolicy:
                  automated:
                    prune: true
                    selfHeal: false
                  syncOptions:
                  - CreateNamespace=true
              ```
            
            * Run the command given below, from terminal. (make sure you are logged in to ocp from terminal)
              ```
                 oc apply -f <<endpoint of the raw content of the above yaml file in config git repo>>
              ```
            * Argo app would appear in Argo UI (as shown in the screen shot below) after successful execution of the command given in the above step.
            <br>
      ![image](./assets/argo_deployment_5.png)


        * Establish Sync
            * Sync starts automatically, command below could executed from the terminal for manual sync 
            ```
              argocd app sync argocd/cloud-pak-deployer-argo-app 
            ```
        * Validate e2e
            * The deployer job gets hooked, post sync. The job start running in OpenShift's cp4d namespace. The status could be seen from Argo CD UI and may look like similar to below screenshot.
            <br>
            
      ![image](./assets/argo_deployment_6.png)

                 
        * Deployer job pulls the image built in earlier step and runs required ansible playbooks from inside the container. It takes the deployment configuration from the config map that was just synched through ArgoCD
        * It takes time to complete the job run dpending on the number of cartidges to be installed as defined in the configuration
        * After the deployer job completes its run, CP4D related operators are installed, as shown below
        <br>
        
      ![image](./assets/argo_deployment_7.png)


        * Ansible play recap could be seen from job's log. CP4D instance URL and admin password are provided as one of the last play's output, as shown in the screenshot below.

      <br>

      ![image](./assets/argo_deployment_8.png)


          * Login using the URL of cp4d instance and 'admin' credential and get the landing page of installed CP4D instance
      ![image](./assets/cloud_pak_4_data.png)

##  5. <a name='Conclusion'></a> Conclusion

* The above solution is implemented for a banking customer in EMEA region.

* Cloud Pak for Deployer is leveraged by many customers across the globe. Slack channel to get the support and to discuss regarding this open-source-software #cloud-pak-deployer-users
* Acknowledgement:
	* Frank Ketelaars	(Information Architecture & Integration tech lead EMEA | Member of Academy of Technology)
	* Fawaz Siddiqi	(IBM Cloud Platform Engineer)
	* Mansura Habiba (Platform Architect , Hybrid Cloud Operations and Platform Management Consulting, AoT Member)
	* Dingane Hlaluku	(Application Consultant, Red Hat Cloud)

