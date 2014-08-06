This documents describes the "Draft 0.2" of the [HDF5-smFRET file format](http://fretbursts.readthedocs.org/en/latest/HDF5_format.html).

> **NOTE:** This is currently a work-in-progress. 
>Comments and suggestions are encouraged from all the interested parties.

##Data fields

### Basic data fields

- **`timestamps_t`**: (array int or float) contains **all** the recorded timestamps
- **`detectors_t`**: (array of integers) contains the detector number for each timestamp in `timestamps_t`. Each physical detector (for example donor and acceptor channels) needs to have a 
unique label (a positive integer including zero). For example, measurements of smFRET and polarization anisotropy with a single donor-acceptor pair have 4 detectors, and it needs 4 different labels.
- **`timestamps_unit`**: (float) time in seconds of one unit increment in timestamps. Normally, `timestamps_t` contains integers and the unit increment is be determined by the acquisition electronics. However, `timestamps_t` can also contain floats and express the time in seconds. In this case `timestamps_unit` will set to 1.
- **`number_confocal_spots`**: (integer) Normally its 1 for single-spot measurements. In multi-spot measurements contains the number of excitation spots.

#### Detector channels

The following fields identify the donor/acceptor detectors. 

- **`detectors_donor`**: (array of ints) list of detectors for the donor channel. A standard smFRET measurement will have only one value. A smFRET with polarization (4 detectors) will have 2 values. For a multi-spot measurement it will contain the list of donor-channel detectors. The order matters.
- **`detectors_acceptor`**: (array of ints) list of detectors for the acceptor channel. A standard smFRET measurement will have only one value. A smFRET with polarization (4 detectors) will have 2 values. For a multi-spot measurement it will contain the list of acceptor-channel detectors. The order matters.

> **NOTE:** If only a single spectral channels is acquired the detector(s) can be put in either `detectors_donor` or `detectors_acceptor` but not in both.

The following fields identify the polarization of the detectors.

- **`detectors_parallel_polarization`** (array of ints) list of detectors for the parallel polarization.
- **`detectors_perpendicular_polarization`** (array of ints) list of detectors for the perpendicular polarization.

> **NOTE:** If no polarization information is acquired these fields should be empty.

### Sample fields

The group **`/sample_parameters`** contains the following fields describing the sample:

- **`number_of_dyes`**: (int) number of different dyes present in the samples. For a standard single-pair FRET measurement the value is 2. For donor-only or acceptor-only measurements the value should be 1. Values larger than 2 are allowed but not currently covered in this document.
- **`donor_dye`** (string) name of the donor dye, or empty string if no donor dye is present.
- **`acceptor_dye`** (string) name of the acceptor dye, or empty string if no acceptor dye is present.
- **`buffer`** (string) free-form description of the sample buffer. For example 'TE50 + 1mM of TROLOX'.

### Measurements setup fields

The group **`/setup_parameters`** contains the following fields describing the measurement setup:

- **`excitation_wavelength_donor`:** (float) excitation wavelength in S.I. units (meters) for the donor dye.
- **`excitation_wavelength_acceptor`:** (float) excitation wavelength in S.I. units (meters) for the acceptor dye.

Optional fields (they may not exist):

- **`excitation_power_donor``** (float) excitation power in S.I. units (W) for the donor dye.
- **`excitation_power_acceptor``** (float) excitation power in S.I. units (W) for the acceptor dye.

- **`detector_type`** (table): first column is the integer containing with the detector label. The second column is a 128-char string with detector name. For example 'MPD red-enhanced gen. 1'.

