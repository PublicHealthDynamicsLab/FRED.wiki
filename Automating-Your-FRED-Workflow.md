When running a large number of simulations, it is challenging to keep track of the steps involved. We strongly recommended that users automate their FRED workflow as much as possible.  

One approach is to create an executable script called, for example, `METHODS`, that captures the steps involved in a FRED analysis.  This enables the users to easily re-run the analysis as needed. Reasons for re-running the analysis might include:

- Some additional variables need to be measured.
- A different set of plots are required.
- The user decides to make a change in parameters.
- The user wants to use an updated version of FRED.

The `METHODS` file also helps to document the steps followed, as might be required for the **Methods** section of a research paper.

As an example, we create a `METHODS` file to capture the steps used in the **Parameter Sweeps** example.

```
% cat METHODS

```

With the above `METHODS` file, if you need to re-run the analysis, you can just type:

```
% METHODS > methods.out 
```

