# siemens-rapidminer-slc-creating-and-reading-altair-abaqus-inp-files
Siemens RapidMiner SLC: creating and reading Altair Abaqus inp files
    %let pgm=Siemens-RapidMiner-slc-creating-and-reading-altair-Abaqus-inp-files ;

    %stop_submission;

    Siemens RapidMiner SLC creating and reading altair Abaqus inp files

    too long to post here; see
    https://github.com/rogerjdeangelis/siemens-rapidminer-slc-creating-and-reading-altair-abaqus-inp-files

    PROCESS

       inp.read     python inp reader function
                    the inp function create python objects that are wasy to modify
       use python   powerfull language to modify inp file
       inp.write    python inp writer function

    CONTENTS

      1 Install abq_parser Abaqus-inp file
      2 Create sample Abaqus-inp file
      3 Read modify and write Abaqus-inp file


    NOTE: If for some reason my posts do not appear or you cannot log into the formum.
    You should see my posts almost daily

    I crosspostto Altair Community, SAS-L and Github

      https://community.altair.com/categories/Community-QA
      https://listserv.uga.edu/scripts/wa-UGA.exe?A0=SAS-L
      https://github.com/rogerjdeangelis  (~3000 slc compatible repositories ~5000 clones every 14 days?))

    For more information on Abaqus-inp
    https://github.com/mrettl/parser_for_abaqus_input_files
    /*   _           _        _ _
    / | (_)_ __  ___| |_ __ _| | |  _ __   __ _ _ __ ___  ___ _ __
    | | | | `_ \/ __| __/ _` | | | | `_ \ / _` | `__/ __|/ _ \ `__|
    | | | | | | \__ \ || (_| | | | | |_) | (_| | |  \__ \  __/ |
    |_| |_|_| |_|___/\__\__,_|_|_| | .__/ \__,_|_|  |___/\___|_|
                                   |_|
    */

    /*--- TEMP DIRECTORY ---*/

    cd /d D:\wpswrkx
    git clone https://github.com/mrettl/parser_for_abaqus_input_files.git
    cd parser_for_abaqus_input_files
    d:/py314/scripts/pip install .

    /*--- OUTPUT ---*/

    D:\wpswrkx\parser_for_abaqus_input_files>d:/py314/scripts/pip install .
    Processing .\.
      Installing build dependencies ... done
      Getting requirements to build wheel ... done
      Preparing metadata (pyproject.toml) ... done
    Requirement already satisfied: numpy>=1.19 in D:\py314\Lib\site-packages (from abq_parser==2.0) (2.3.5)
    Collecting ply>=3.11 (from abq_parser==2.0)
      Downloading ply-3.11-py2.py3-none-any.whl.metadata (844 bytes)
    Downloading ply-3.11-py2.py3-none-any.whl (49 kB)
    Building wheels for collected packages: abq_parser
      Building wheel for abq_parser (pyproject.toml) ... done
      Created wheel for abq_parser: filename=abq_parser-2.0-py3-none-any.whl size=8101 sha256=4f85bd7c82c4c3d7406037e935b1865e50588a34e55269b225345220ce1fc18e
      Stored in directory: C:\Users\roger\AppData\Local\Temp\pip-ephem-wheel-cache-kj2aguab\wheels\d2\ab\08\2041745ed31d55d8f72f68e2aecb65441e20b3b8a680bd38b2
    Successfully built abq_parser
    Installing collected packages: ply, abq_parser
    Successfully installed abq_parser-2.0 ply-3.11

    /*--- TEST ---*/

    python -c "from abq_parser import inp; print('ok')"

    /*--- OUTPUT ---*/

    ok

    /*___                        _                                   _       _                __ _ _
    |___ \    ___ _ __ ___  __ _| |_ ___   ___  __ _ _ __ ___  _ __ | | ___ (_)_ __  _ __    / _(_) | ___
      __) |  / __| `__/ _ \/ _` | __/ _ \ / __|/ _` | `_ ` _ \| `_ \| |/ _ \| | `_ \| `_ \  | |_| | |/ _ \
     / __/  | (__| | |  __/ (_| | ||  __/ \__ \ (_| | | | | | | |_) | |  __/| | | | | |_) | |  _| | |  __/
    |_____|  \___|_|  \___|\__,_|\__\___| |___/\__,_|_| |_| |_| .__/|_|\___||_|_| |_| .__/  |_| |_|_|\___|
                                                              |_|                   |_|
    minimal example
    */

    %utlfkil(D:\inp\demo_modified.inp);

    data _null_;
      input;
      file "D:\inp\demo.inp";
      put _infile_;
    cards4;
    *Heading
    ** demo
    *Node
    1, 0., 0., 0.
    2, 1., 0., 0.
    3, 1., 1., 0.
    4, 0., 1., 0.
    *Element, type=CPS4
    1, 1, 2, 3, 4
    ;;;;
    run;

    /**************************************************************************************************************************/
    /* D:\inp\demo.inp                                                                                                        */
    /*                                                                                                                        */
    /* *Heading                                                                                                               */
    /* ** demo                                                                                                                */
    /* *Node                                                                                                                  */
    /* 1, 0., 0., 0.                                                                                                          */
    /* 2, 1., 0., 0.                                                                                                          */
    /* 3, 1., 1., 0.                                                                                                          */
    /* 4, 0., 1., 0.                                                                                                          */
    /* *Element, type=CPS4                                                                                                    */
    /* 1, 1, 2, 3, 4                                                                                                          */
    /**************************************************************************************************************************/

    /*____                      _                       _ _  __                      _ _         _
    |___ /   _ __ ___  __ _  __| |  _ __ ___   ___   __| (_)/ _|_   _ __      ___ __(_) |_ ___  (_)_ __  _ __
      |_ \  | `__/ _ \/ _` |/ _` | | `_ ` _ \ / _ \ / _` | | |_| | | |\ \ /\ / / `__| | __/ _ \ | | `_ \| `_ \
     ___) | | | |  __/ (_| | (_| | | | | | | | (_) | (_| | |  _| |_| | \ V  V /| |  | | ||  __/ | | | | | |_) |
    |____/  |_|  \___|\__,_|\__,_| |_| |_| |_|\___/ \__,_|_|_|  \__, |  \_/\_/ |_|  |_|\__\___| |_|_| |_| .__/
                                                                |___/                                   |_|
    NOTE:
       inp.read    inp reader function
       use python   powerfull language to modify inp file
       inp.write    inp writer function

    %utlfkil(D:\inp\demo_modified.inp);

    options validvarname=v7;
    options set=PYTHONHOME "D:\py314";
    proc python;
    submit;
    from pathlib import Path
    from abq_parser import inp

    source_file = Path(r"D:\inp\demo.inp")
    output_file = Path(r"D:\inp\demo_modified.inp")

    content = inp.read_from_file(str(source_file))

    node_block = None
    for block in content:
        if block["keyword"] == "*NODE":
            node_block = block
            break

    if node_block is None:
        raise ValueError("No *NODE block found in the input file.")

    node_block["data"][0] = [1, 10.0, 0.0, 0.0]

    inp.write_to_file(str(output_file), content)

    print(f"Read from: {source_file}")
    print(f"Wrote to:  {output_file}")
    endsubmit;
    run;


    /**************************************************************************************************************************/
    /*  Altair SLC                                                                                                            */
    /*                                                                                                                        */
    /* The PYTHON Procedure                                                                                                   */
    /*                                                                                                                        */
    /* Read from: D:\inp\demo.inp                                                                                             */
    /* Wrote to:  D:\inp\demo_modified.inp                                                                                    */
    /*                                                                                                                        */
    /*------------------------------------------------------------------------------------------------------------------------*/                                                                                                                        */
    /* INPUT                 |      MODIFIED                                                                                  */
    /*                       |                                                                                                */
    /* D:\inp\demo.inp       |      D:\inp\demo_modified.inp                                                                  */
    /*                       |                                                                                                */
    /* *Heading              |      *HEADING                                                                                  */
    /* ** demo               |      ** demo                                                                                   */
    /* *Node                 |      *NODE                                                                                     */
    /* 1, 0., 0., 0.         |      1, 10.0, 0.0, 0.0   ==> Was 1, 0., 0., 0.<===                                             */
    /* 2, 1., 0., 0.         |      2, 1.0, 0.0, 0.0                                                                          */
    /* 3, 1., 1., 0.         |      3, 1.0, 1.0, 0.0                                                                          */
    /* 4, 0., 1., 0.         |      4, 0.0, 1.0, 0.0                                                                          */
    /* *Element, type=CPS4   |      *ELEMENT, TYPE=CPS4                                                                       */
    /* 1, 1, 2, 3, 4         |      1, 1, 2, 3, 4                                                                             */
    /**************************************************************************************************************************/

    /*
    | | ___   __ _
    | |/ _ \ / _` |
    | | (_) | (_| |
    |_|\___/ \__, |
             |___/
    */

    1                                          Altair SLC        12:34 Wednesday, July 15, 2026

    NOTE: Copyright 2002-2025 World Programming, an Altair Company
    NOTE: Altair SLC 2026 (05.26.01.00.000758)
          Licensed to Roger DeAngelis
    NOTE: This session is executing on the X64_WIN11PRO platform and is running in 64 bit mode

    NOTE: AUTOEXEC processing beginning; file is C:\wpsoto\autoexec.sas

    NOTE: AUTOEXEC processing completed

    1         options validvarname=v7;
    2         options set=PYTHONHOME "D:\py314";
    3         proc python;
    4         submit;
    5         from pathlib import Path
    6         from abq_parser import inp
    7
    8         source_file = Path(r"D:\inp\demo.inp")
    9         output_file = Path(r"D:\inp\demo_modified.inp")
    10
    11        content = inp.read_from_file(str(source_file))
    12
    13        node_block = None
    14        for block in content:
    15            if block["keyword"] == "*NODE":
    16                node_block = block
    17                break
    18
    19        if node_block is None:
    20            raise ValueError("No *NODE block found in the input file.")
    21
    22        node_block["data"][0] = [1, 10.0, 0.0, 0.0]
    23
    24        inp.write_to_file(str(output_file), content)
    25
    26        print(f"Read from: {source_file}")
    27        print(f"Wrote to:  {output_file}")
    28        endsubmit;

    NOTE: Submitting statements to Python:


    29        run;
    NOTE: Procedure python step took :
          real time : 0.902
          cpu time  : 0.015

    NOTE: Submitted statements took :
          real time : 1.008
          cpu time  : 0.109

    /*              _
      ___ _ __   __| |
     / _ \ `_ \ / _` |
    |  __/ | | | (_| |
     \___|_| |_|\__,_|

    */
