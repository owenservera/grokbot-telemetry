# sandbox_telemetry_parse — 2026-12-16 08:22:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3446785 lines=7540
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3360 |
| `process_role_sample` | 3360 |
| `store_fuse_start` | 810 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 3360} |
| `chromeGpuPssKb` | {'int': 3360} |
| `chromeOtherPssKb` | {'int': 3360} |
| `chromeProcesses` | {'int': 3360} |
| `chromeProfiles` | {'int': 3360} |
| `chromeRendererMaxPssKb` | {'int': 3360} |
| `chromeRendererPssKb` | {'int': 3360} |
| `chromeRenderers` | {'int': 3360} |
| `chromeTabs` | {'int': 3360} |
| `chromeTabsProbedProfiles` | {'int': 3360} |
| `chromeUtilityPssKb` | {'int': 3360} |
| `desktopPssKb` | {'int': 3360} |
| `hostPssKb` | {'int': 3360} |
| `kind` | {'str': 3360} |
| `memAvailableKb` | {'int': 3360} |
| `memTotalKb` | {'int': 3360} |
| `otherPssKb` | {'int': 3360} |
| `processes` | {'int': 3360} |
| `pssFallbackProcesses` | {'int': 3360} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3360} |
| `boundedLogPssKb` | {'int': 3360} |
| `boxNodeOtherPssKb` | {'int': 3360} |
| `cookiePersistPssKb` | {'int': 3360} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3360} |
| `execDaemonWindowProcesses` | {'int': 3360} |
| `execDaemonWindowPssKb` | {'int': 3360} |
| `kind` | {'str': 3360} |
| `playwrightServerPssKb` | {'int': 3360} |
| `playwrightWorkerPssKb` | {'int': 3360} |
| `sandHostPssKb` | {'int': 3360} |
| `sessionSyncPssKb` | {'int': 3360} |
| `supervisorPssKb` | {'int': 3360} |
| `uaGovernorPssKb` | {'int': 3360} |
| `unrecognizedNodeProcesses` | {'int': 3360} |
| `unrecognizedNodePssKb` | {'int': 3360} |
| `webBotAuthPssKb` | {'int': 3360} |
| `windowRouterPssKb` | {'int': 3360} |
| `xfcePanelPssKb` | {'int': 3360} |
| `xvfbPssKb` | {'int': 3360} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 810} |
| `kind` | {'str': 810} |
| `source` | {'str': 810} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3360 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
