# Reviewer information

Reviewer: Marios Kalomenopoulos \
Reviewee: Luka Vujeva, Rico Ka Lok Lo

# Modules to be reviewed


<table width="300">
  <tr>
    <th width="40%">Module</th>
    <th width="20%">Wiki Page</th>
    <th width="40%">Overall Status</th>
  </tr>
  <tr>
    <td><code>lenscat.catalog</code></td>
    <td><a href="https://github.com/lenscat/lenscat/wiki/Code-review-for-lenscat.catalog">here</a></td>
    <td> Review in progress </td>
  </tr>
  <tr>
    <td><code>lenscat.utils</code></td>
    <td><a href="https://github.com/lenscat/lenscat/wiki/Code-review-for-lenscat.utils">here</a></td>
    <td>Review in progress </td>
  </tr>

</table>

# Review Telecons
- [Aug 8, 2024](https://github.com/lenscat/lenscat/wiki/Minutes-for-review-call-on-Aug-8-2024)

# Review statements (MK)

First of all, thanks for collecting this lenses catalogue and making it public.

I played with the code, and my comments are the following:

1) The Streamlit App works great! Thanks for looking into this [[here](https://github.com/lenscat/lenscat-streamlit-app/commit/51f2f15191006a927f25fa1641f3ef8efcfabd2a)].

2) All the links work in the GitHub page, apart from the `Master Lens Database` [https://test.masterlens.org/index.php]. I'm getting a permission error, when I click it.

3) I checked the installation steps and the examples! The steps are easy to follow and all work with no problems. Only some small comments:

* 3a) Some references have a `[FIXME]` remark. Not sure if this is something to look at.
* 3b) Should an error be thrown if unphysical values are set for RA, DEC and zlens? I tried for example negative redshifts, RAs and other extreme values of DEC. The code was (correctly) throwing an error if i_min>i_max, but apart from that, it wasn't complaining. Not sure if you want to include a quick exception, in case someone makes a typo there.
* 3c) Similarly to 3b), the `searched_prob_threshold` is accepting values >1. Again, I don't think this is a fundamental problem, since it's just plotting the full sky with all the catalogue samples. Just mentioning in case you want to "throw an error" there. Also, for the example of `GW170814_skymap.fits.gz`, the plot zooms out to the full sky for `p=0.85` (for example) and if using the default value of `searched_prob_threshold` it will again show the full sky with all the lenses in it (which I assume makes sense, since asking for 100% probability).

In summary, I think the code works great. There are no serious issues, and in practice my comments are just suggestions.

---------------------------------

All the comments above have been addressed in `lenscat` v0.1.6! 