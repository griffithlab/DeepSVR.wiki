## Create a Deep Learning Classifier Using a pre-processed pickle file

The Deep Learning classifier presented in this manuscript has been stored as a .json file in the `/DeepSVR/data/` directory, however, we have provided the ability to recreate the classifier using the `manual_review_classifier/data/training_data.pkl` file.

### USAGE:
python3 CreateClassifier.py \<training data path>
* \<training data path> = the training data path should point to a .pkl file that has the following labels:
  ['call', 'normal_VAF', 'normal_depth', 'normal_other_bases_count', 'normal_ref_avg_basequality', 'normal_ref_avg_clipped_length',
 'normal_ref_avg_distance_to_effective_3p_end', 'normal_ref_avg_distance_to_q2_start_in_q2_reads', 'normal_ref_avg_mapping_quality',
 'normal_ref_avg_num_mismaches_as_fraction', 'normal_ref_avg_pos_as_fraction', 'normal_ref_avg_se_mapping_quality',
 'normal_ref_avg_sum_mismatch_qualities', 'normal_ref_count', 'normal_ref_num_minus_strand', 'normal_ref_num_plus_strand',
 'normal_ref_num_q2_containing_reads', 'normal_var_avg_basequality', 'normal_var_avg_clipped_length',
 'normal_var_avg_distance_to_effective_3p_end', 'normal_var_avg_distance_to_q2_start_in_q2_reads', 'normal_var_avg_mapping_quality',
 'normal_var_avg_num_mismaches_as_fraction', 'normal_var_avg_pos_as_fraction', 'normal_var_avg_se_mapping_quality',
 'normal_var_avg_sum_mismatch_qualities', 'normal_var_count', 'normal_var_num_minus_strand', 'normal_var_num_plus_strand',
 'normal_var_num_q2_containing_reads', 'tumor_VAF', 'tumor_depth', 'tumor_other_bases_count', 'tumor_ref_avg_basequality',
 'tumor_ref_avg_clipped_length', 'tumor_ref_avg_distance_to_effective_3p_end', 'tumor_ref_avg_distance_to_q2_start_in_q2_reads',
 'tumor_ref_avg_mapping_quality', 'tumor_ref_avg_num_mismaches_as_fraction', 'tumor_ref_avg_pos_as_fraction',
 'tumor_ref_avg_se_mapping_quality', 'tumor_ref_avg_sum_mismatch_qualities', 'tumor_ref_count', 'tumor_ref_num_minus_strand',
 'tumor_ref_num_plus_strand', 'tumor_ref_num_q2_containing_reads', 'tumor_var_avg_basequality', 'tumor_var_avg_clipped_length',
 'tumor_var_avg_distance_to_effective_3p_end', 'tumor_var_avg_distance_to_q2_start_in_q2_reads', 'tumor_var_avg_mapping_quality', 
 'tumor_var_avg_num_mismaches_as_fraction', 'tumor_var_avg_pos_as_fraction','tumor_var_avg_se_mapping_quality',
 'tumor_var_avg_sum_mismatch_qualities', 'tumor_var_count', 'tumor_var_num_minus_strand', 'tumor_var_num_plus_strand',
 'tumor_var_num_q2_containing_reads', 'solid_tumor']

### EXAMPLE: 
python3 CreateClassifier.py /data/training_data.pkl
