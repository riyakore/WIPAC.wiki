Few code snippets for implementing the Weighted KS Test on two datasets.

- Weighted CDF
```
# empirical cumulative distribution function - here empirical stands for real world observations
# returns x_sorted - sorted values, cdf - the cumulative distribution (from 0 to 1)
def weighted_ecdf(energy, weights):
    
    # Sort by the values
    order = np.argsort(energy)
    x_sorted = energy[order]
    w_sorted = weights[order]

    # Weighted cumulative sum
    cum_w = np.cumsum(w_sorted)
    total_w = cum_w[-1] # last value of the weights will be the total sum of all the weights

    # normalizing the cdf
    cdf = cum_w / total_w
    return x_sorted, cdf
```

- KS Test: 1
```
def weighted_ks_2samp(hawc_data, hawc_weights, icecube_data, icecube_weights):
    """
    Weighted two-sample Kolmogorov-Smirnov test (no p-value).
    Returns:
        ks_stat : the maximum distance between the two weighted CDFs
    """
    # this will return a normalized ecdf
    x1_sorted, cdf1 = weighted_ecdf(hawc_data, hawc_weights)
    x2_sorted, cdf2 = weighted_ecdf(icecube_data, icecube_weights)

    # initializing the counters
    i1 = 0
    i2 = 0
    d_max = 0.0
    n1 = len(x1_sorted)
    n2 = len(x2_sorted)

    # initializing cdf values
    c1 = 0.0
    c2 = 0.0

    # are we iterating through all the values of the energy data????
    # this while loop is a very time consuming step
    # make this better
    while i1 < n1 and i2 < n2:
        v1 = x1_sorted[i1]
        v2 = x2_sorted[i2]
        if v1 < v2:
            c1 = cdf1[i1]
            i1 += 1
        elif v2 < v1:
            c2 = cdf2[i2]
            i2 += 1
        else:
            c1 = cdf1[i1]
            c2 = cdf2[i2]
            i1 += 1
            i2 += 1
        d = abs(c1 - c2)
        if d > d_max:
            d_max = d

    # If one array is exhausted, continue stepping through the other
    # need to make this a conditional thing instead of two more while loops
    # three while loops will take a lot of time
    while i1 < n1:
        # dont need this again
        c1 = cdf1[i1]
        i1 += 1
        d = abs(c1 - c2)
        if d > d_max:
            d_max = d

    while i2 < n2:
        # same here
        c2 = cdf2[i2]
        i2 += 1
        d = abs(c1 - c2)
        if d > d_max:
            d_max = d

    return d_max  # no p-value for the weighted case
```

- KS Test: 2
```
def weighted_ks_2samp_optimized(x1_sorted, cdf1, x2_sorted, cdf2):
    i1, i2 = 0, 0
    d_max = 0.0
    c1, c2 = 0.0, 0.0
    n1, n2 = len(x1_sorted), len(x2_sorted)

    while i1 < n1 or i2 < n2:
        
        if i2 >= n2 or (i1 < n1 and x1_sorted[i1] < x2_sorted[i2]):
            c1 = cdf1[i1]
            i1 += 1
            
        elif i1 >= n1 or x2_sorted[i2] < x1_sorted[i1]:
            c2 = cdf2[i2]
            i2 += 1
            
        else:
            c1 = cdf1[i1]
            c2 = cdf2[i2]
            i1 += 1
            i2 += 1

        d = abs(c1 - c2)
        if d > d_max:
            d_max = d

    return d_max
```

- KS Test: 3
```
def weighted_ks_2samp_vectorized(x1, w1, x2, w2):
    
    x1_sorted, cdf1 = weighted_ecdf(x1, w1)
    x2_sorted, cdf2 = weighted_ecdf(x2, w2)
    # For each point in x1_sorted, interpolate the CDF of sample 2.
    interp_cdf2 = np.interp(x1_sorted, x2_sorted, cdf2, left=0, right=1)
    d1 = np.max(np.abs(cdf1 - interp_cdf2))
    # Repeat in reverse: for each point in x2_sorted, interpolate the CDF of sample 1.
    interp_cdf1 = np.interp(x2_sorted, x1_sorted, cdf1, left=0, right=1)
    d2 = np.max(np.abs(cdf2 - interp_cdf1))
    
    return max(d1, d2)
```

- KS Test: 4
```
def ks_w2(data1, data2, wei1, wei2):

    # Sort each data set
    idx1 = np.argsort(data1)
    idx2 = np.argsort(data2)
    d1_sorted = data1[idx1]
    w1_sorted = wei1[idx1]
    d2_sorted = data2[idx2]
    w2_sorted = wei2[idx2]

    cwei1 = np.concatenate((
        [0],
        np.cumsum(w1_sorted) / w1_sorted.sum()
    ))
    cwei2 = np.concatenate((
        [0],
        np.cumsum(w2_sorted) / w2_sorted.sum()
    ))

    merged = np.concatenate((d1_sorted, d2_sorted))
    merged_sorted = np.unique(np.sort(merged))

    cdf1_idx = np.searchsorted(d1_sorted, merged_sorted, side='right')
    cdf2_idx = np.searchsorted(d2_sorted, merged_sorted, side='right')
    cdf1we = cwei1[cdf1_idx]
    cdf2we = cwei2[cdf2_idx]

    return np.max(np.abs(cdf1we - cdf2we))
```