# client客户端对象
## reset client
* reset client提供了对kubernetes 资源的CRUD resetful API的封装
* 需要指定资源的GroupVersion 
```
 var kubeconfig *string
    if home := homeDir(); home != "" {
        kubeconfig = flag.String("kubeconfig", filepath.Join(home, ".kube", "config"), "(optional) absolute path to the kubeconfig file")
    } else {
        kubeconfig = flag.String("kubeconfig", "", "absolute path to the kubeconfig file")
    }
    flag.Parse()
 
    // use the current context in kubeconfig
    config, err := clientcmd.BuildConfigFromFlags("", *kubeconfig)
    if err != nil {
        panic(err.Error())
    }
    config.APIPath = "api"
    config.GroupVersion = &corev1.SchemeGroupVersion
    config.NegotiatedSerializer = scheme.Codecs
    restClient, err := rest.RESTClientFor(config)
    if err != nil {
        panic(err.Error())
    }
    result := &corev1.PodList{}
    restClient.Get().Namespace("test").Resource("pods").VersionedParams(&metav1.ListOptions{Limit: 500}, scheme.ParameterCodec).Do(context.Background()).Into(result)
    for _, item := range result.Items {
        fmt.Printf("name is%s and status is %s\n", item.Name, item.Status.Phase)
    }
```
## client set
* ClientSet在Reset Client的基础上添加了对Resource和Version的管理方法。
* 每个Resource看成一个客户端
* ClientSet是多个客户端的集合
* Resource和Version以函数的形式暴露给客户端
```
kubeConfig := kubeconfig_demo.BuildConfig()
	config, err := clientcmd.BuildConfigFromFlags("", *kubeConfig)
	if err != nil {
		panic(err.Error())
	}
	clientSet,err:=kubernetes.NewForConfig(config)
	if err!=nil {
		panic(err.Error())
	}
	list,err := clientSet.CoreV1().Pods("test").List(context.Background(),metav1.ListOptions{Limit:20})
	if err!=nil{
		panic(err.Error())
	}
	for _,item:=range list.Items{
		fmt.Printf("name is%s and status is %s\n", item.Name, item.Status.Phase)
	}
```
## dynamic client
* 跟client set类似，不仅可以操作K8s的内置资源，还能操作CRD
* DynamicClient的处理过程将Resource（例如PodList）转换成Unstructured结构类型，Kubernetes的所有Resource都可以转换为该结构类型。处理完成后，再将Unstructured转换成PodList
```
	kubeConfig := kubeconfig_demo.BuildConfig()
	config, err := clientcmd.BuildConfigFromFlags("", *kubeConfig)
	if err != nil {
		panic(err.Error())
	}
	dynamicClient, err := dynamic.NewForConfig(config)
	if err != nil {
		panic(err.Error())
	}
	gvr := schema.GroupVersionResource{Group: "", Version: "v1", Resource: "pods"}
	unstructuredObj, err := dynamicClient.Resource(gvr).Namespace("test").List(context.Background(), metav1.ListOptions{Limit: 500})
	if err != nil {
		panic(err.Error())
	}
	podList := &corev1.PodList{}
	err = runtime.DefaultUnstructuredConverter.FromUnstructured(unstructuredObj.UnstructuredContent(), podList)
	if err != nil {
		panic(err)
	}
	for _, item := range podList.Items {
		fmt.Printf("name is%s and status is %s\n", item.Name, item.Status.Phase)
	}
```
## discovery cilent
主要用于发现Kubernetes API Server所支持的资源组、资源版本、资源信息
```
kubeConfig := kubeconfig_demo.BuildConfig()
	config, err := clientcmd.BuildConfigFromFlags("", *kubeConfig)
	if err != nil {
		panic(err.Error())
	}
	discoveryClient, err := discovery.NewDiscoveryClientForConfig(config)
	if err != nil {
		panic(err.Error())
	}
	group, list, err := discoveryClient.ServerGroupsAndResources()
	if err != nil {
		panic(err.Error())
	}
	fmt.Printf("APIGroup is %v\n", group)
	for _, item := range list {
		gv,err:= schema.ParseGroupVersion(item.GroupVersion)
		if err!=nil{
			panic(err.Error())
		}
		for _, resource := range item.APIResources {
			fmt.Println(resource.Version)
			fmt.Printf("Resource Name is %v and group is %v and Version is %v and kind is %v\n", resource.Name,gv.Group, gv.Version, resource.Kind)
		}
	}
```