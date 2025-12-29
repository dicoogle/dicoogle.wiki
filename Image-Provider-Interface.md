\subsection{Image Analysis Provider Interface}

This section describes the available methods of the IAP interface, namely, their intent and functionality.

\subsubsection{Infer}
The infer method is used to run analysis tasks on $Dataset$ objects. It receives the dataset to analyze, the model to use in the inference, identified by its ID, and the module parameters, if applicable. Optionally, ROIs can be defined in the dataset to select areas within its items to analyze. These can only be applied to DICOM or image-type datasets. If the data type of the dataset does not match the data type of the selected model, the request will be aborted. If multiple objects are specified in the Dataset, a separate inference task will be created for each object.

This method outputs a list of tasks that, once completed, return $Inference$ objects (Table \ref{tab:inferencedtd}). One task for each item in the Dataset is created. The inferences can contain DICOM objects such as image overlays or parametric maps defined according to the DICOM standard, DICOM annotations, as defined in the Bulk Annotation supplement in JSON format, or image metrics, such as biomarker calculations. Annotations can come both as a DICOM object or directly in the JSON format. The JSON format is included here for ease of use in integrations with other systems. Inference tasks run asynchronously in Dicoogle, managed through a dedicated thread pool.

\begin{table*}[]
\caption{Description of the inference object}
\label{tab:inferencedtd}
\resizebox{\textwidth}{!}{\begin{tabular}{|l|l|c|l|}
\hline
\multicolumn{1}{|c|}{{\ul \textbf{Name}}} &
  \multicolumn{1}{c|}{{\ul \textbf{Type}}} &
  {\ul \textbf{Required}} &
  \multicolumn{1}{c|}{{\ul \textbf{Description}}} \\ \hline
metrics & Map & N & Contains a set of arbitrary metrics produced in the inference \\ \hline
dicomResources & List & N & A list of DICOM resources (uris) produced in this inference \\ \hline
annotations    & List & N & List of annotations in JSON format produced in this inference \\ \hline
explanation    & List & N & List of explanation objects to explain this inference \\ \hline
\end{tabular}}
\end{table*}

\subsubsection{List models}
The list models method is used to return a list of all the ready-to-use models of the provider. Models have an identifier that must be unique within the provider and a name. This method returns a list of $Model$ objects that contain all the information about a specific model, including the detailed list of the model labels, if applicable. 

\subsubsection{Datastore}
The datastore method stores $Dataset$ objects in a specific provider. This method is used to upload labeled datasets to be used in model creation or training. Using the existing querying mechanisms available at the PACS, viewer applications can, for example, build datasets from a specific modality, date, and/or other characteristics present in the metadata. Alternatively, this method can be used to upload the data that is to be analyzed by the model before issuing an inference request.

\subsubsection{Model training info}
This method provides a detailed description of the training information of a model. Depending on how the model was loaded, this information might not always be available. The method returns a $TrainingInfo$ object that contains the metrics achieved by the model, such as precision, accuracy, the current epoch, the total number of epochs, and others. The purpose of this method is to allow client applications to monitor the training status of a model when applicable. It can also be used to list general model details.

\subsubsection{Create model}
The create model operation allows users to create new analysis models based on datasets previously created and uploaded to the provider. This is a complex operation and depends on the capabilities of the provider to dynamically generate analysis algorithms given a labeled dataset. This method can receive a set of generic parameters to control the model generation process. At this moment, the framework was designed to work with AutoML technologies that can streamline this operation, albeit at the risk of a less-tuned model. This feature allows researchers to easily create new models from datasets collected from the viewer application.

\subsubsection{Train model}
This method trains a model by giving it a specific dataset. It returns a task identifier that allows client applications to keep track of the training job, and can be used to cancel it preemptively.

\subsubsection{Stop training}
This method cancels a training task. The identifier returned by the train model endpoint must be used here to identify the task to cancel.

\subsubsection{Delete model}
This method orders the deletion of the model from the provider. It effectively removes the model from the available list of models, triggering the removal process from the provider, which can vary from turning off a webservice or uninstalling a model.

\subsubsection{Available endpoints}
This method returns a list of the methods from this interface implemented by the provider. For example, if the provider only supports inference, then this method must return that only the infer method is supported. 

If this method is not implemented by a provider, it is assumed that no methods are available and the provider will be ignored by Dicoogle. This method is important for enabling client applications to adapt to the varying functionalities of different providers, as not all providers may support every feature of the interface.

\subsubsection{Is available}
This method returns the availability of the provider. Since some providers may depend on external services, it may be required to perform an availability check to assess whether the provider is ready for use. It is up to the provider to implement a method that is faithful to verify the availability of the service(s) on which it may depend.

\subsection{Web Service Definition}
The interface methods presented in the previous section were integrated into Dicoogle via HTTP servlets. This section details the most relevant servlets and their functionality.

\subsubsection{Datastore servlet}
The datastore servlet is used to upload $Dataset$ objects to providers, used in model creation/training. These objects were described in section \ref{sec:data_modelling}. This is a POST request that expects a JSON body, which will control the functionality of this endpoint. If the body contains a dataset identifier for an existing dataset managed by Dicoogle and a provider identifier, this will trigger the provider's datastore method with the dataset already present in Dicoogle. 

Alternatively, the body can contain data to create a new dataset, namely the specification of a $Datasource$ and $Dataset$. In this instance, the dataset can be immediately uploaded to the provider if an identifier is provided, or stored locally in Dicoogle. Manifest files are used to describe locally stored datasets. If a provider is specified, Dicoogle will not try to fetch the data and will offload that responsibility to the provider. 

Lastly, for datasets managed by Dicoogle, if multiple datastore requests are used to upload data to the same dataset, the data will be appended to the dataset, and the dataset version will be incremented. This information is tracked in the manifest file.

The dataset creation process depends on its datatype: DICOM, Image, or CSV. Datasource objects are used to locate the data, so the servlet supports the creation of datasets with local or remote data. The data cannot be sent directly through the request body to prevent large HTTP requests and support asynchronous processing of the request.

Using the ROIExtractor tool from the SDK, IAP plugins can transform DICOM datsets into image datasets. This allows the integration of algorithms that do not ingest DICOM data. When creating a dataset from DICOM objects, a list of ROIs can be supplied for each item. It is possible to send a list of unique identifiers and the DICOM level (series or instance) those identifiers refer to. For example, if uploading a DICOM dataset and a series object is specified and ROIs are provided, the plugin can fetch the instances belonging to the series object and extract the ROIs from each instance. If the series has 10 instances and one ROI is provided that intercepts all of them, this means a dataset will be created with 10 images. 

The servlet returns a success status if it can process the request and initiate the datastore task. A task identifier is returned to track its progress, as the datastore request will run asynchronously.

\subsubsection{Infer servlet}
This servlet handles inference requests and is implemented as a POST request, with query parameters specifying the provider and model identifier, and a body containing a $Dataset$ to run the inference on. Table \ref{tab:inferencerequestdtd} shows the details of the request. Similar to datastore requests, inferences run asynchronously in Dicoogle through the Task API, so clients must monitor the task status. Fig. \ref{fig:infer_flow} describes the action flow within this servlet. A Datasource object is used to locate the data. Dicoogle checks the availability of the provider before forwarding the request. If the request is performed successfully, a task identifier is returned to the client application.

\begin{table*}[!t]
\caption{Description of the inference request object}
\label{tab:inferencerequestdtd}
\resizebox{\textwidth}{!}{\begin{tabular}{|l|l|c|l|}
\hline
\multicolumn{1}{|c|}{{\ul \textbf{Name}}} &
  \multicolumn{1}{c|}{{\ul \textbf{Type}}} &
  {\ul \textbf{Required}} &
  \multicolumn{1}{c|}{{\ul \textbf{Description}}} \\ \hline
providerID & String & Y & Identifies the provider that hosts the model \\ \hline
modelID & String & Y & Identifies the model \\ \hline
dataset      & Object & Y & The dataset to infer. Check Table \ref{tab:datasetdtd} for details  \\ \hline
parameters    & object & Conditionally & Model parameters need to be present if the model has parameters that are required  \\ \hline
\end{tabular}}
\end{table*}

%\begin{figure}[!t]
%\centerline{\includegraphics[scale=1]{figures/infer_flow.pdf}}
%\caption{Activity diagram of an inference request depicted in UML notation.}
%\label{fig:infer_flow}
%\end{figure}

\begin{figure}[!t]
\centerline{\includegraphics[scale=0.15]{sequence_inference.png}}
\caption{Sequence diagram depicting an inference request.}
\label{fig:infer_flow}
\end{figure}

Inference is supported at the Instance and Series level, the latter being available only for non-WSI images. When dealing with instances, it is possible to specify a list of ROIs to delimit the area to run the inference. For example, when requesting inferences for a CT scan, it is possible to request an inference over the series object (which contains all the images from the scan) and specify a 3D ROI where the z coordinate will delimit the scans to use. In this case, it is assumed that all the images from the scan have the same dimensions. 

If the object is a series object, then all images from the series will be sent for analysis. However, when ROIs are selected, the request is assumed to be an inference over a specific list of regions determined by the ROIs.

If the target model does not support DICOM data and ROIs are specified, the ROIExtractor component can be used to extract the ROIs images to send to the provider for inference. Once the result is obtained and contains annotations, their coordinates need to be translated so that they fit in the original DICOM file. This mechanism allows the framework to use algorithms that may not be able to consume DICOM data. 

\subsubsection{List models servlet}
This servlet is used to list all the available models from all the providers. Optionally, the provider identifier can be specified to list models only from that provider. Client applications can use this endpoint to retrieve the installed and available ML plugins from Dicoogle. Each plugin is first tested with the "isAvailable" method for availability. If available, the "listModels" method from each plugin is executed, and the result is aggregated and sent in the response. An example response is available in Fig. \ref{figure:listmodels}

\begin{figure}[!t]
\centering
\begin{lstlisting}[style=mylisting]
[
 {
  "models": [
   {
    "name": "Cytoplasm model",
    "id": "cyto",
    "type": "",
    "description": null,
    "creationDate": 1705415956387,
    "dataType": "IMAGE",
    "labels": [],
    "parameters": [
     {
      "type": "NUMBER",
      "name": "diameter",
      "defaultValue": 0.0,
      "description": "Average diameter in pixels of the cells.",
      "choices": null
     },
     {
      "type": "ENUM",
      "name": "channel0",
      "defaultValue": "",
      "description": "Channel to segment",
      "choices": [{"name": "Grayscale", "value": 0}]
     }
    ]
   }
  ],
  "datasets": [],
  "name": "provider-cellpose"
 }
]
\end{lstlisting}
\caption{Example response for the List Providers endpoint (Cellpose provider). This example showcases a model with input parameters.}
\label{figure:listmodels}
\end{figure}
%% else use the following coding to input the bibitems directly in the
%% TeX file.

\end{document}