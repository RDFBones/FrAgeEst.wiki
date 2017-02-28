# General structure of investigation

In the context of RDFBones, the age estimation of human skulls is regarded as an investigation, i.e. a research process carried out to obtain a clearly defined output. Therefore, Investigation.FrAgeEst is a subclass of ‘Investigation’. For each investigation carried out, a new instance of Investigation.FrAgeEst is generated.

[[/Graphs_FrAgeEst/Investigation.JPG]]

## Parts of an investigation
In general, each FrSexEst investigation has four sub-processes:
* [Planning.FrAgeEst](Planning.FrAgeEst)
* [StudyDesignExecution.FrAgeEst](StudyDesignExecution.FrAgeEst)
* [EstimatingAgeBasedOnDegreeOfSexualization (i.e. drawing a conclusion)](EstimatingAgeBasedOnDegreeOfSexualization (i.e. drawing a conclusion))
* Documenting

These sub-processes are considered as parts of an FrAgeEst investigation – expressed by the object property restrictions ‘has part’ some.

The planning phase includes the study design which is specific to each investigation of the type FrAgeEst. During the planning phase, the specific study design of FrAgeEst is concretized as a plan. For each FrAgeEst investigation there exists a specific plan that formulates how the study design is applied to the material. This plan may affect the execution of the study design. For further information see [planning](Planning FrAgeEst).

During the study design execution, the material which is to be included in an investigation is selected. This is referred to as specimen collection process. On the selected material (=specimen), the assays are carried out, i.e. the relevant traits of FrAgeEst are evaluated. The data collected in this way are transformed afterwards to obtain the age estimation. For further information see study design execution.

Ossification of the neurocranial sutures has been used as an age characteristic

Based on the degree of ossification of the neurocranial sutures, the researcher then estimates the age of the skull. Drawing a conclusion may be realized by rigorously assigning labels for age (for example 'Open' or 'Closed') to all values of the degree of ossification that fall within a disjunctively and exhaustively defined intervall. Alternatively, conclusions may be understood as expert judgements that consider all kinds of relevant context information. For example, the state of preservation, the number of evaluated traits or further information on specific characteristics of a given population that may affect the reliability of the age estimation. For further information and discussion see drawing a conclusion.

The documentation is a complicated and still open issue. It may refer to publications or other documents emanating from an investigation. Thus, for an FrAgeEst investigation, an instance of documenting may be created which can be related to different kinds of Documents via the 'has specified input' property. On the other hand, documentation may refer to the way in which RDFBones keeps track of all ontology changes, i.e. which instances were created by whom and when. At the moment, there is no definite conception of how and what kind of documentation is realised in RDFBones and therefore the documentation phase remains an open issue in FrSexEst as well.

## Clarifying the notion of “investigation”, “study design” and “study design execution”

In the context of FrAgeEst, the study design execution consists of the selection of one human skull or parts of one human skull (=specimen collection) and the evaluation of all traits (=assays) available on this skull or these parts of the skull.

A single FrAgeEst investigation comprises several study design executions carried out on several human skulls. The study design which is executed (StudyDesign.FrAgeEst) remains the same across all execution steps and is therefore defined as an instance and not a subclass of ‘Study design’.

Thus, for each instance of Investigation.FrAgeEst several instances of StudyDesignExecution.FrSexEst are to be generated, unless the investigation is carried out on a single human skull. In other words, each investigation comprises one study design execution for each skull and not one study design execution on several skulls.