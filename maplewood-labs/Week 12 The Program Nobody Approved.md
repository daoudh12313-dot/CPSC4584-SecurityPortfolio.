Prepared by: Maplewood SOC dynamic-analysis team
Sample    : pharma_check (the same file you analyzed)
Environment: isolated Linux VM, generic Ubuntu 22.04 image, no pharmacy data
              present, all outbound traffic logged and BLOCKED
Run       : one run, 120 seconds
Report ID : d548080cf2
TIMELINE (seconds after start)
[+000.01]  execve      ./pharma_check
[+000.01]  openat      /tmp/.pharma.pid  O_WRONLY|O_CREAT  -> created, wrote process ID
[+000.02]  sigaction   SIGHUP -> handler installed
[+000.03]  memory      base64 literal decoded in memory: "this is not a legit string"
                       (not written to disk, not transmitted)
[+000.03]  openat      /var/lib/pharmacy/patient_records/  -> ENOENT (directory does
                       not exist in this image)
[+000.04]  connect     185.220.101.47:443  -> BLOCKED by sandbox firewall
[+000.04]  network     TLS client hello started; connection never completed
[+030.04]  connect     185.220.101.47:443  -> BLOCKED (retry)
[+060.04]  connect     185.220.101.47:443  -> BLOCKED (retry)
[+090.04]  connect     185.220.101.47:443  -> BLOCKED (retry)
[+120.00]  sandbox ends the run; process still alive
ANALYST NOTES FROM THE SANDBOX TEAM
  * The program tried to reach 185.220.101.47 on a repeating schedule.
  * No bytes of any payload left the sandbox, and no reply was received, so what
    the program would send or receive is not known.
  * The patient records directory does not exist in this image, so behavior that
    depends on that data could not be observed.
  * A single 120-second run cannot rule out delayed or condition-dependent
    behavior, and it cannot show what happens on the real pharmacy terminal.
==============================================================================
""" % run_id
    print(report)
    with open("sandbox_report.txt", "w", encoding="utf-8") as fh:
        fh.write(report)
    print("Saved a copy as sandbox_report.txt in this folder.")
    print(%s)" % run_id)
    return 0
if __name__ == "__main__":
    sys.exit(main())
