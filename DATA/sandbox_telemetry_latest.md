# sandbox_telemetry_parse — 2026-12-15 00:23:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2063091 lines=4539
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2014 |
| `process_role_sample` | 2014 |
| `store_fuse_start` | 503 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 2014} |
| `chromeGpuPssKb` | {'int': 2014} |
| `chromeOtherPssKb` | {'int': 2014} |
| `chromeProcesses` | {'int': 2014} |
| `chromeProfiles` | {'int': 2014} |
| `chromeRendererMaxPssKb` | {'int': 2014} |
| `chromeRendererPssKb` | {'int': 2014} |
| `chromeRenderers` | {'int': 2014} |
| `chromeTabs` | {'int': 2014} |
| `chromeTabsProbedProfiles` | {'int': 2014} |
| `chromeUtilityPssKb` | {'int': 2014} |
| `desktopPssKb` | {'int': 2014} |
| `hostPssKb` | {'int': 2014} |
| `kind` | {'str': 2014} |
| `memAvailableKb` | {'int': 2014} |
| `memTotalKb` | {'int': 2014} |
| `otherPssKb` | {'int': 2014} |
| `processes` | {'int': 2014} |
| `pssFallbackProcesses` | {'int': 2014} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2014} |
| `boundedLogPssKb` | {'int': 2014} |
| `boxNodeOtherPssKb` | {'int': 2014} |
| `cookiePersistPssKb` | {'int': 2014} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2014} |
| `execDaemonWindowProcesses` | {'int': 2014} |
| `execDaemonWindowPssKb` | {'int': 2014} |
| `kind` | {'str': 2014} |
| `playwrightServerPssKb` | {'int': 2014} |
| `playwrightWorkerPssKb` | {'int': 2014} |
| `sandHostPssKb` | {'int': 2014} |
| `sessionSyncPssKb` | {'int': 2014} |
| `supervisorPssKb` | {'int': 2014} |
| `uaGovernorPssKb` | {'int': 2014} |
| `unrecognizedNodeProcesses` | {'int': 2014} |
| `unrecognizedNodePssKb` | {'int': 2014} |
| `webBotAuthPssKb` | {'int': 2014} |
| `windowRouterPssKb` | {'int': 2014} |
| `xfcePanelPssKb` | {'int': 2014} |
| `xvfbPssKb` | {'int': 2014} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 503} |
| `kind` | {'str': 503} |
| `source` | {'str': 503} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2014 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
