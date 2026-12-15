 ## $\color{#6d1371}{\text{🚲🌈⛰️LSD, Developmental Plasticity, Psychedelic States, and Transcriptional Reprogramming}}$

My high-school graphic design teacher once told me something that stuck with me: kindergarteners will draw all kinds of colorful figments of their imaginations when given a blank sheet of paper, whereas twelfth graders would likely roll their eyes. She questioned where that enthusiasm went. I have remained fascinated (and also saddened) by the possibility that something about our developmental openness becomes constrained as we mature.

I am interested in the connection between psychedelics and the endogenous experience of being a child. Although these are very different states, I see a potential overlap involving heightened sensory exploration, imaginative flexibility, altered perception, and reduced constraints on cognition.

Carhart-Harris’s entropic brain hypothesis proposes that psychedelic states involve increased diversity and entropy in certain patterns of brain activity, potentially resembling aspects of developmentally earlier states of consciousness [2]. Neuroimaging research has demonstrated that LSD alters functional connectivity, including expanding connectivity from the primary visual cortex and changing communication between regions involved in self-referential processing [3]. I find the developmental comparison particularly interesting, although direct equivalence between infant and psychedelic brain states has not been established. Research on infant consciousness suggests that large-scale neural networks emerge early in development but continue to mature throughout infancy and childhood [4].

Savino et al. (2026) found that lysergic acid diethylamide (LSD) induces transcriptional changes that oppose gene-expression signatures associated with brain ageing and neurodegeneration [1]. Using human prefrontal cortex transcriptomic datasets spanning the lifespan, the researchers constructed age-associated expression signatures and compared them with LSD-induced transcriptional changes in animal models. They identified opposing expression patterns involving synaptic and dendritic programmes, alongside programmes associated with gliogenesis and cell adhesion.

Remarkably, they also found evidence that LSD attenuated amyloid-beta-induced structural, molecular, and transcriptional alterations in primary mouse cortical cultures. These experiments included changes in MAP2-positive dendritic architecture, PSD95 expression, and GFAP-associated astrocyte activation [1].

I am particularly interested in whether other psychedelics, especially iboga alkaloids, produce comparable transcriptional signatures.

Ibogaine has an interesting relationship with glial cell line-derived neurotrophic factor (GDNF). He and Ron (2006) demonstrated that short-term ibogaine exposure in SH-SY5Y cells induces sustained GDNF expression through a positive autoregulatory feedback loop. Initial GDNF upregulation activates its signalling pathway, which subsequently promotes further GDNF expression [5]. Marton et al. (2019) also found dose- and region-dependent changes in GDNF and BDNF expression following ibogaine administration in rats, including increased GDNF expression in the ventral tegmental area and substantia nigra at 24 hours [6].

This raises a question I would like to investigate:

Does GDNF autoregulation following ibogaine and related alkaloids induce broader transcriptional programmes that oppose age-associated changes in neuronal gene expression?

I would be interested in investigating whether GDNF-RET signalling contributes to changes in synaptic maintenance, dendritic architecture, and neuronal plasticity, and whether these changes overlap with the transcriptional programmes identified by Savino et al.

Another question that interests me involves endogenous tryptamine metabolism and neurodevelopment. Emanuele et al. (2010) reported elevated urinary bufotenine concentrations in a small cohort of adults with severe autism spectrum disorder compared with controls [7]. I wonder whether endogenous tryptamine metabolism could be relevant to developmental phenotypes sometimes described through the concept of neoteny, or the retention of certain juvenile characteristics into adulthood.

This is highly speculative. The study measured peripheral urinary bufotenine rather than brain concentrations, and it did not establish a causal relationship with neurodevelopment or neoteny. Nevertheless, I find it interesting to consider whether endogenous neuromodulatory pathways might contribute to individual differences in sensory processing, developmental trajectories, or neuronal plasticity.

Computational research direction

I am interested in approaching these questions through comparative transcriptomics and computational genomics.

One possibility would be to construct a comparative framework using publicly available gene-expression datasets from different pharmacological perturbations, including LSD, ibogaine, noribogaine, and other psychoplastogens, alongside human brain-ageing and neurodegeneration datasets.

I would like to investigate whether these compounds produce shared or distinct transcriptional signatures, particularly in pathways involving neurotrophic signalling, synaptic function, dendritic development, and cellular maintenance.

### $\color{#6d1371}{\text{✨☁️ Proposed Computational Methods}}$
Some computational approaches I would be interested in exploring include:

1. Differential gene-expression analysis: Using DESeq2 or limma to identify genes responding to different pharmacological perturbations.
2. Gene Set Enrichment Analysis (GSEA): Comparing ranked transcriptional signatures to identify pathways that are consistently upregulated or downregulated across conditions [8].
3. Cross-dataset signature comparison: Using rank-based correlations, enrichment analysis, and independent validation to investigate whether different compounds produce opposing or convergent ageing-associated signatures.
4. Gene co-expression networks: Using methods such as WGCNA to identify groups of genes that change together and potentially represent coordinated biological programmes.
5. Gene-regulatory analysis: Investigating transcription-factor binding motifs, regulatory elements, alternative splicing, and potential interactions between transcriptional regulators and downstream gene-expression networks.

I would also want to account for batch effects, species differences, treatment duration, dose, and cellular composition. Single-cell or single-nucleus RNA sequencing could help distinguish changes occurring within individual cell populations from changes caused by differences in cell-type abundance.

I am particularly interested in how computational genomics can move beyond identifying differentially expressed genes toward understanding the regulatory relationships that produce these expression patterns.

This is one reason Ian Korf’s research interests caught my attention. His work on gene regulation, alternative splicing, motif finding, sequence analysis, and protein-DNA interactions connects directly to questions about how molecular information is organized and translated into biological function [11,12].

I would be interested in learning how methods developed for identifying regulatory sequences and distinguishing biological signal from noise could be applied to comparative transcriptomic studies of neuronal plasticity and ageing.

Ultimately, I am interested in understanding whether different biological perturbations can shift neuronal gene-regulatory networks toward transcriptional states associated with greater plasticity or resistance to age-associated damage.

Could these molecular changes identify pathways involved in maintaining neuronal function or protecting against age-associated damage?

That is the broader question I would like to explore through computational biology.

### $\color{#6d1371}{\text{References}}$
1. <a id="ref1"></a> Savino, A., et al. (2026). Lysergic Acid Diethylamide Induces Transcriptional Changes Opposing Signatures of Brain Ageing and Neurodegeneration. Aging Cell, 25(11), e70793. https://doi.org/10.1111/acel.70793
2. <a id="ref2"></a> Carhart-Harris, R. L. (2014). The entropic brain: a theory of conscious states informed by neuroimaging research with psychedelic drugs. Frontiers in Human Neuroscience, 8, 20. https://doi.org/10.3389/fnhum.2014.00020
3. <a id="ref3"></a> Carhart-Harris, R. L., et al. (2016). Neural correlates of the LSD experience revealed by multimodal neuroimaging. Proceedings of the National Academy of Sciences, 113(17), 4853–4858. https://doi.org/10.1073/pnas.1518377113
4. <a id="ref4"></a> Markers of consciousness in infants: Towards a cluster-based approach. (2024). Acta Paediatrica. https://doi.org/10.1111/apa.17449
5. <a id="ref5"></a> He, D. Y., & Ron, D. (2006). Autoregulation of glial cell line-derived neurotrophic factor expression: implications for the long-lasting actions of the anti-addiction drug, Ibogaine. FASEB Journal, 20, 2420–2422. https://doi.org/10.1096/fj.06-6394fje
6. <a id="ref6"></a> Marton, S., et al. (2019). Ibogaine Administration Modifies GDNF and BDNF Expression in Brain Regions Involved in Mesocorticolimbic and Nigral Dopaminergic Circuits. Frontiers in Pharmacology, 10, 193. https://doi.org/10.3389/fphar.2019.00193
7. <a id="ref7"></a> Emanuele, E., et al. (2010). Elevated urine levels of bufotenine in patients with autistic spectrum disorders and schizophrenia. Neuro Endocrinology Letters, 31(1), 117–121. PMID: 20150873.
8. <a id="ref8"></a> Subramanian, A., et al. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102
9. <a id="ref9"></a> Love, M. I., Huber, W., & Anders, S. (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biology, 15, 550. https://doi.org/10.1186/s13059-014-0550-8
10. <a id="ref10"></a> Zhang, Y., et al. (2020). ComBat-seq: batch effect adjustment for RNA-seq count data. NAR Genomics and Bioinformatics, 2(3), lqaa078. https://doi.org/10.1093/nargab/lqaa078
11. <a id="ref11"></a> Haghani, V., et al. (2024). Improving rigor and reproducibility in chromatin immunoprecipitation assay data analysis workflows with Rocketchip. bioRxiv [Preprint]. https://doi.org/10.1101/2024.07.10.602975
12. <a id="ref12"></a> Korf Lab, University of California, Davis. Research interests and computational genomics resources. https://korflab.github.io/

