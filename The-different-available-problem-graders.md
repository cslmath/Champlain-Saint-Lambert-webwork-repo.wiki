## Quick Summary:

- the default grader is the "average grader": the student's grade is the average of all correctly filled answer blank (note that the MathObjects "Matrix" class counts as _one_ blank, if that is used).

- The other available graders (which must be correctly selected in the problem code) are:
    - "standard problem grader": assigns full credit if all answers are correct, and zero credit otherwise.
    - "full-partial grader": gives full credit if the last answer is correct, no matter what the other answers are, and partial credit (like the average problem grader) otherwise.
    - "weighted grader": allows you to assign a weight to each answer blank in a problem.
    - "weighted grader with the credit answer option": allows you to specify one answer blank to be the final answer which, if answered correctly, will provide full credit for all other answer blanks in the problem.
    - "incremental weighted grader": awards a certain amount of credit for answering a certain number of parts correctly.

For the details (including the code snippets to use them), see: http://webwork.maa.org/wiki/WeightedGrader