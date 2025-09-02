# recall_topic_modeling

Analysis code for the publication Natural language processing captures memory content associated with shared neural patterns at encoding by Kim, J, Ranganath, C, Barnett, A

This code will take the recall transcripts (corrected for spelling and naming discrepancies) and fit topic models, transform each participants recall into a vector of topic proportions and then find the similarity between topic proportion vectors in every pair of participants. This is iterated across a range of topic numbers and estimated 100 times each using different random seeds for the topic model fitting.

Additionally, it takes the extracted voxel data from glasses regions of interest and then estimates event level voxel activation patterns between the movies viewed and recalled and calculates the correlation between these patterns for each event for all pairs of participants.

Finally, the statistics are run to examine the relationships between the topic similarity and multivoxel pattern similarity, and plot figures