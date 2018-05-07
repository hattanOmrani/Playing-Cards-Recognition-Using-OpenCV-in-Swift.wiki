Welcome to the Playing-Cards-Recognition-Using-OpenCV-in-Swift wiki!

#### To communicate with OpenCv from swift ####
Three files are needed:
OpenCVWrapper.h:
      the interface to the Objective-C code.
      EX: + (NSString *)imagePreprocessing:(UIImage *)source{}
OpenCVWrapper.mm
      Where openCv is imported and the implementation is. 
      EX: implementation for: + (NSString *)imagePreprocessing:(UIImage *)source{......}
Bridging header 
      The bridging header tells Swift code about the Objective-C code that is available. 
Then: from Swift call: OpenCVWrapper.imagePreprocessing(image);