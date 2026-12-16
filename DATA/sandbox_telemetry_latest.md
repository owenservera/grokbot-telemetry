# sandbox_telemetry_parse — 2026-12-16 06:12:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3348269 lines=7329
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3264 |
| `process_role_sample` | 3264 |
| `store_fuse_start` | 791 |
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
| `chromeBrowserPssKb` | {'int': 3264} |
| `chromeGpuPssKb` | {'int': 3264} |
| `chromeOtherPssKb` | {'int': 3264} |
| `chromeProcesses` | {'int': 3264} |
| `chromeProfiles` | {'int': 3264} |
| `chromeRendererMaxPssKb` | {'int': 3264} |
| `chromeRendererPssKb` | {'int': 3264} |
| `chromeRenderers` | {'int': 3264} |
| `chromeTabs` | {'int': 3264} |
| `chromeTabsProbedProfiles` | {'int': 3264} |
| `chromeUtilityPssKb` | {'int': 3264} |
| `desktopPssKb` | {'int': 3264} |
| `hostPssKb` | {'int': 3264} |
| `kind` | {'str': 3264} |
| `memAvailableKb` | {'int': 3264} |
| `memTotalKb` | {'int': 3264} |
| `otherPssKb` | {'int': 3264} |
| `processes` | {'int': 3264} |
| `pssFallbackProcesses` | {'int': 3264} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3264} |
| `boundedLogPssKb` | {'int': 3264} |
| `boxNodeOtherPssKb` | {'int': 3264} |
| `cookiePersistPssKb` | {'int': 3264} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3264} |
| `execDaemonWindowProcesses` | {'int': 3264} |
| `execDaemonWindowPssKb` | {'int': 3264} |
| `kind` | {'str': 3264} |
| `playwrightServerPssKb` | {'int': 3264} |
| `playwrightWorkerPssKb` | {'int': 3264} |
| `sandHostPssKb` | {'int': 3264} |
| `sessionSyncPssKb` | {'int': 3264} |
| `supervisorPssKb` | {'int': 3264} |
| `uaGovernorPssKb` | {'int': 3264} |
| `unrecognizedNodeProcesses` | {'int': 3264} |
| `unrecognizedNodePssKb` | {'int': 3264} |
| `webBotAuthPssKb` | {'int': 3264} |
| `windowRouterPssKb` | {'int': 3264} |
| `xfcePanelPssKb` | {'int': 3264} |
| `xvfbPssKb` | {'int': 3264} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 791} |
| `kind` | {'str': 791} |
| `source` | {'str': 791} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3264 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
