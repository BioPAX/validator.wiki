# BioPAX Validation rules and best practices

Those marked with **`*`** require more discussion.

For information about BioPAX ontology classes and properties, 
please refer to the [specification](https://github.com/BioPAX/specification), [owldoc](http://www.biopax.org/owldoc/Level3/), [webprotege](http://www.biopax.org/webprotege/).

## 1. Domain, Range and Cardinality 

1.1 During OWL import, the validator converts most cardinality errors into "syntax errors" and does not stop (greedy behavior).

1.2 Cardinality rules that check min/max/exact (incl. 'functional') OWL property restrictions.

1.2.1 Set organism for [_ProteinReference_](http://www.biopax.org/owldoc/Level3/classes/ProteinReference___1157453009.html) (must be warning for generic PRs, i.e., those with [_memberEntityReference_](http://www.biopax.org/owldoc/Level3/objectproperties/memberEntityReference___-183347625.html), and - error for non-generic PRs)

1.2.2 _Complex_ cellular location (it is convenient for users if the components of the complex also have the matching cellular location.)

1.2.3 Rules that check inverse-functional property restriction.

1.3 Instances of highly abstract ontology classes; e.g., more specific sub-classes should be used instead of _Conversion_, _PhysicalEntity_, and _EntityReference_.

1.4 Prevent unnecessarily generic interactions, e.g., complex assemblies represented as conversions.

1.5 Dangling RDF IDs (BioPAX elements)

1.6 References/property values to objects (IDs) that are absent from the file/model (dangling).

1.7 _ModificationFeature_ should have a value for _featureLocation_ (warning)

<strike>1.8 _PhysicalEntity_ (and subclasses) should have _displayName_ (warning)</strike> see 2.24

1.9 _ControlledVocabulary_ (and subclasses) should have a value for the _term_ property (warning)

1.10 _Catalysis.controlType_ - only "ACTIVATION"

1.11 _TemplateReactionRegulation.controlType_ - either "ACTIVATION" or "INHIBITION"

## 2. Proper Semantics
(use of properties, sub-properties, chemical semantics, etc.)

2.1 _Conversion_ shouldn't have participants, but instead should have participant sub-properties, like left and right, filled. (fortunately, Paxtools throws _UnsupportedOperationException_ on attempts to update _participant_ directly, which the validator should report)

2.2 _PathwayStep_ (in a _Pathway.pathwayOrder_) - if listed in the _nextStep_ property of another _PathwayStep_, must have not empty intersection of participants of their _stepProcess_-es (_Process_ is an interaction or pathway).

<del>2.3 _PathwayStep.stepProcess_ (or _stepConversion_) - the same component (_Process_) must be found in the corresponding _Pathway.pathwayComponent_ property (may use _Process.isPathwayComponentOf()_ to check).</del>

2.4  Check for long display names (property: _displayName_) e.g. >25 characters is not good because it doesn't display well on a computer screen (best practice). For _Provenance_, this is 50.

2.5 Note: _ComplexAssembly_ is always reversible? We can't say, it depends on the complex

2.6 If _BiochemicalPathwayStep_ is used, its _stepDirection_ must be set (otherwise, consider using _PathwayStep_ instead), and step process's _catalysisDirection_ must be the same or empty value, and step conversion's _conversionDirection_ - the same or REVERSIBLE.

<del>2.7 If stepDirection of _BiochemicalPathwayStep_ is not empty then ‘direction’ of the _Catalysis_ instance is either blank, "REVERSIBLE" or the same.</del> merged to 2.6

2.8 _Pathway.organism_ - for multi-organism networks must specify organism on the component physical entities (within interactions) and pathways, instead of using this property. What to do if it's not the case? Three options: skip, delete this one, or rewrite nested organism properties with this value. Warn if a pathway and its component have different (not null) 'organism' value. 

2.9 _dataSource_ - should be used to describe the latest source of the data, not all (set cardinality=1 constraint).

2.10 Warn on OWL documentation elements rdfs:comment usage in Entities. Entity.comment property should be used instead. Auto-replace. (in the Paxtools (SimpleReader only), rdfs:comment is converted to bp:comment, and the warning propagates to the validator)

2.11 _BiochemicalPathwayStep_ - only one conversion interaction can be ordered at a time, though multiple catalysis or modulation instances can be part of one step. _Conversion_ usage is restricted to the _stepConversion_ property (BP3 OWL have been updated accordingly by Emek.)

<del>2.12 _BiochemicalPathwayStep_ - intended for use when the direction of the reaction is not clear and should not be used otherwise (use _PaswayStep_ then; BioPAX L3 may change implementation how direction is stored, pending resolution of open issue).</del> merged into 2.6

2.13 _Conversion_ - check entity conservation, e.g. entities, like proteins should be the same on both sides of a conversion, just in different states (_Transport.LEFT_ participants are the same as _Transport.RIGHT_, but in different compartment.)

<del>2.14 Check that if a direction is specified in _BiochemicalPathwayStep.stepDirection_, then the corresponding _conversionDirection_ property (of the _Conversion_) in the _stepConversion_ property is specified as "REVERSIBLE".</del> merged into 2.6

2.15 * Post-translational modifications match the sequence, e.g. phosphorylation modification position actually happens on a residue that can be phosphorylated e.g. STY residues. If sequence is not present in the protein reference, give a warning that this rule could not be checked. (Version 2.0 of rule: Normalize sequence i.e. if sequence is not there, use the sequence ID to get it from an online database)

<del>2.16 Directions to be consistent, i.e. that a reaction that goes left to right is not specified as going in the opposite direction in the _BiochemicalPathwayStep_</del> merged into 2.6

2.17 * _intraMolecular_ must agree for connected BindingFeatures.

2.18 Physical entities that reference the same _EntityReference_ must be in different states (i.e. features on the _PhysicalEntity_ can't be exactly the same on another _PhysicalEntity_, e.g. two proteins that reference the same _ProteinReference_ must have different phosphorylation states.

2.19 Warning if participants of a single complex span multiple cellular compartments. Actually check for valid compartment spanning e.g. nucleus does not touch extracellular space, so you can't have a complex that spans these compartments without having participants also in the intermediate compartments. Perhaps, GO "Cellular Component" could be used to automatically check this, since it has 'part of' relationships between compartments. [thinking...] *

2.20 _ComplexAssembly_ has at least one complex on one side.

2.21 Warning on participants of one interaction span multiple cellular compartments.  (`*` now just CL terms are compared, but the ontology tree may be required).

2.22 _BiochemicalReaction_ (base) - the participants on one side don't change compartments on the other side (otherwise it should be a _BiochemicalReactionWithTransport_).

2.23 _EntityReference_ (its subclasses) should have at least one _UnificationXref_ (best practice)

2.24 <strike>Missing names in _ProteinReference_ - it would be useful to set at least the protein _displayName_ in _ProteinReference_. </strike> Encourage the use of _displayName_ for the following things: Protein, ProteinReference, SmallMolecule*, Dna*, Rna*, etc. (all classes that have this property)  This is mostly for convenience (should be warning).

2.25 Usually complexes have more than one component, unless stoichiometry greater than one was set on the single component, as would be done for a homodimer.

2.26 Warn on typical 'NULL' values in any field.  The typical null values that we sometimes encounter is 'NIL', 'nil' (case insensitive), 0, -1 for certain fields where that doesn't make sense, like database IDs.  The validation rule uses a dictionary of frequently seen ''null'' values and corresponding fields that should be checked.

2.27 Warn if two different kind (i.e., having different entity reference) physical entities have a name in common. [not sure if we need this]

2.28 * _memberPhysicalEntity_ – use of this property is not recommended (warning). It is only defined to support legacy data in certain databases. In general, the _EntityReference_ class should be used to create generic groups of physical entities, however there are some cases where this is not possible (e.g., generic _Complex_). 

2.29 A feature listed in _notFeature_ or _feature_ properties should be also listed in the corresponding _EntityReference.entityFeature_ list.

2.30 * The stoichiometric coefficients of the left and the right sides of a _Conversion_ should match to each other if it is not a _Degradation_ (TODO: make clear...)

2.31 A _Conversion_ should be of type _ComplexAssembly_ if a complex is formed and the _PhysicalEntity_ participants are not modified during the process.

2.32 If a _PhysicalEntity_ participates in a _Conversion_ as a component of a _Complex_, then it should have a _BindingFeature_ for clarity; if not, i.e. if it participates in a reaction as a separate molecule, then two _PhysicalEntities_ (one as a participant and one as a _Complex_ component) should be used.

## 3. Controlled Vocabularies

3.1 _CellularLocationVocabulary_ -> GO:0005575 cellular component. If a location is unknown then no term should be specified (do not use the GO term for 'cellular component unknown' GO:0008372) + As this is the old/synonymous term name for the GO:0005575, this actually means - do not use the term "cellular_component" itself; so only children are allowed)

3.2 _EvidenceCodeVocabulary_ -> BioCyc Evidence Ontology probably won't be part of MI because the groups unfortunately don't collaborate.  Also, because there are new evidence code CVs that are coming out every now and then, we should probably make this rule a 'warning' level, as not everyone will want to use, in practice, the CVs we recommend - MI "interaction detection method", "participant identification method", "feature detection method" children; Pathway Tools Evidence Ontology may also be used. It allows multiple terms, at least one should be from the recommended CV.

3.3 _ExperimentalFormVocabulary_ -> PSI-MI: children of 
["participant identification method"](http://www.ebi.ac.uk/ontology-lookup/?termId=MI%3A0002), 
["experimental role"](http://www.ebi.ac.uk/ontology-lookup/?termId=MI%3A0495), 
["experimental preparation"](http://www.ebi.ac.uk/ontology-lookup/?termId=MI%3A0346).

3.4 * _SequenceModificationVocabulary_ >>>

3.4.1 * For _Protein_, only covalent modifications at specific positions can be used <del>, children of "biological feature"</del>. Update: use PSI MOD ontology here; terms under 
[MOD:01156](http://www.ebi.ac.uk/ontology-lookup/?termId=MOD%3A01156) and 
[MOD:01157](http://www.ebi.ac.uk/ontology-lookup/?termId=MOD%3A01157) 
(also because PSI-MI ["post translation modification"](http://www.ebi.ac.uk/ontology-lookup/?termId=MI%3A0120) terms are now obsolete and should no longer be used).

3.4.2 For _Rna_ and _Dna_, it should not be from MI or MOD. Which CV to use for RNA and DNA? Sequence Ontology has some CV terms for DNA, e.g,. [SO:0000306](http://www.ebi.ac.uk/ontology-lookup/?termId=SO%3A0000306) is "methylated_base_feature", a child of "modified_base_site". We will continue searching for more CVs that are useful.

3.5 _SequenceRegionVocabulary_ -> controlled vocabulary of sequence regions, such as InterPro or [Sequence Ontology](http://www.ebi.ac.uk/ontology-lookup/browse.do?ontName=SO) (SO);

3.6 _CellVocabulary_ -> [Cell Type Ontology](http://www.ebi.ac.uk/ontology-lookup/browse.do?ontName=CL) (CL).

3.7 _InteractionVocabulary_ -> [MI: "interaction type"](http://www.ebi.ac.uk/ontology-lookup/?termId=MI%3A0190) branch.

3.8 _RelationshipTypeVocabulary_ -> [MI: "cross reference type" branch](http://www.ebi.ac.uk/ontology-lookup/?termId=MI%3A0353).

3.9 _TissueVocabulary_ -> [BRENDA Tissue Ontology](http://www.ebi.ac.uk/ontology-lookup/browse.do?ontName=BTO) (BTO).

3.10 _PhenotypeVocabulary_ - this is only the type, not the value (e.g. for a synthetic lethal interaction, the phenotype is "viability", specified by ID: [PATO:0000169, "viability"](http://www.ebi.ac.uk/ontology-lookup/?termId=PATO%3A0000169), not the value (specified by 
ID: [PATO:0000718, "lethal (sensu genetics)"](http://www.ebi.ac.uk/ontology-lookup/?termId=PATO%3A0000718).) 
There may occur _patoData_ property. [PATO:0001995 "organismal quality"](http://www.ebi.ac.uk/ontology-lookup/?termId=PATO%3A0001995) term and its children; PATO:0000169 "viability" but no its children. [TODO: more?..]

## 4. Syntax

BioPAX Validator greedily collects problems that happen during the model is read and built by Paxtools and reports them as "syntax error". Such errors should be tackled first, because they are often the root cause for other (post-model, semantic) errors and warnings. In other words, one would see an exception (failure) or get into less apparent trouble when using such BioPAX data in another application. For example, Paxtools would fail and exit, Protege - fail to open it or simply set some of values to null, etc.

4.1 Deal with syntax errors in XML, RDF, OWL. This is a problem for users that don't use paxtools, jena or XML aware API to create BioPAX OWL files or to catch problems when editing OWL file in a text editor. (validator reports errors popped from paxtools, jena parser, while loading pathway data; can use OWL API; there are issues, however, it may be difficult to collect all errors at one pass when loading it through paxtools/jena.)

4.2 * Some support (e.g. syntax check, CVs, Xrefs) for Levels 1 and 2. [done, but more rules are to be implemented]

4.3 A global BioPAX element's identifier - URI (value of _rdf:about_ -  or _xml:base_ + _rdf:ID_); must be a valid URI (RFC 2396). For some of _UtilityClass_ objects, such as _EntityReference_ (and its subclasses), _ControlledVocabulary_ (and subclasses) and _PublicationXref_ (but not for other Xref types), as well as for _Pathways_ where stable Reactome, KEGG, etc. IDs exist, prefer using [Identifiers.org](http://www.identifiers.org) based standard URIs.

## 5. Xref Rules

5.1 Use database names from [MIRIAM](http://www.ebi.ac.uk/compneur-srv/miriam-main/) where possible for 'db' property (it also contains regexps to validate ID format), otherwise, use children terms of MI "database citation". PSI-MI group mentioned that they are working with MIRIAM group to standardize database names CV. Warn if an xref (or specific types of xrefs) does not contain either 'db' or 'id' values, or both.

5.2 db: create a list of commonly misspelled database names which we can recognize and automatically correct. Miriam may have errors (e.g., wrong regexp for uniprot, - FIXED), or no synonyms for some databases (then unofficial synonyms and those from MI can be used).

5.3 id: use MIRIAM to check ID format. 

5.4 * id: keep version separate from the identifier (e.g., CAA61361.2 => id=CAA61361, idVersion=2), for CV IDs, keep the namespace with the ID, like "GO:01234" not "01234" is naturally achieved by applying a regexp; however, correction of such errors can be implemented. (There is no universal way to recognize "version" in any type of bio identifier).

5.5 _UnificationXref_ applicability (i.e., limit its usage, - list BioPAX types and what their unification xrefs can/cannot refer to, e.g.: _Dna_ or _Rna_ - NOT UniProt; _PhysicalEntity_ - NOT Gene Ontology; etc.): 

5.5.1 UniProt - only for proteins (protein references)

5.5.2 GO IDs shouldn't be in unification xref of physical  entities. 

5.5.3 BioSource - use only "Taxonomy" 

5.5.4 Interaction - not PSI-MI

5.5.5 ProteinReference - not Entrez Gene, not OMIM...

5.5.6 Provenance - is a data source and, normally, should not use any unification xrefs with 'db' property equals: 'UniProt', 'RefSeq', 'Go', or 'MI', etc. (i.e., - known bio resources); but, e.g., x.db=Miriam, x.id=Reactome (or http://identifiers.org/reactome) may be correct.

5.6 * Use an "ID mapper" to check/advise that best, not deprecated values are used (this might make the application heavy).

5.7 A db="Entrez Gene" ("NCBI Gene"), "HGNC", "HGNC Symbol", "OMIM", etc., Xref should be _RelationshipXref_ type if attached to a _ProteinReference_.  Only a reference to the same object in another database should be a _UnificationXref_, and a gene is not a protein.

# 6. Unnecessary Duplication

6.1 Duplicate _Protein_ instances - only create one _Protein_ instance for each protein state.  E.g., there are 2 BLK protein instances that are identical.  It would be ok to create 2 BLKs if they were different states of the same protein 'BLK', such as BLK-nuleus and BLK-cytoplasm, or BLK-phosphorylated@T77.  Each of these states would reference the same protein reference instance.

6.2 Duplicate names rule: if you add a name to standard name or display name, don't add it to name (but in the BioPAX Level 3 the opposite is advised)

6.3 Warn when utility classes are duplicated.  Users are allowed to reuse instances of classes like _RelationshipTypeVocabulary_ if needed. Sometimes they may create a lot of these, but it is unnecessary and these take up extra space in the file.  This is an example of a rule that could have an 'fix the data' option which would remove all of the redundant instances and update the references accordingly to point to the single remaining instances.

6.3.1 Only create one _ProteinReference_ instance for each type of protein, as determined by _UnificationXref_, e.g. the one having db="HPRD" or "UniProt".

6.3.2 Different unification xrefs should point to different resources (should not be semantically equivalent). (IR: However, BioPAX spec. allows this)

## 7. Topology and Structure

<del>7.1 Pathway inclusions should be acyclic</del> (note: biopax-validator reports as warning)

## 8. (reserved)

## 9. (reserved)

## * 10. Advanced Validation and Analysis
(these rules may be fuzzy, depend on external mappers and validators, and difficult to check)

10.1 sequence is correct

10.2 entity feature is consistent with location, sequence, etc.

10.3 multiple unification xrefs are about the same thing...

10.3.1 unification xrefs are of the same organism, which matches the one specified by _organism_ property (if applicable)

10.4 xref.id is actually present in the database (xref.db)

