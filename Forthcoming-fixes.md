Fixes for 7.3.5

This version will almost break Tetrad sessions saved under previous versions from the interface; you should keep the datasets from those sessions if needed before using the new version and re-load them in the new session. This change was required as part of an effort to make the codebase professional.

1. Enforced class naming convention (Capital letter followed by camel case) throughout the code.
1. Fixed null pointer problem for PcMb.
1. Fixed knowledge issue for PcMax.
1. Fixed null pointer problem for FaskVote.