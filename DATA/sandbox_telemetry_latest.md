# sandbox_telemetry_parse — 2026-12-17 03:28:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4316771 lines=9390
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4209 |
| `process_role_sample` | 4209 |
| `store_fuse_start` | 962 |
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
| `chromeBrowserPssKb` | {'int': 4209} |
| `chromeGpuPssKb` | {'int': 4209} |
| `chromeOtherPssKb` | {'int': 4209} |
| `chromeProcesses` | {'int': 4209} |
| `chromeProfiles` | {'int': 4209} |
| `chromeRendererMaxPssKb` | {'int': 4209} |
| `chromeRendererPssKb` | {'int': 4209} |
| `chromeRenderers` | {'int': 4209} |
| `chromeTabs` | {'int': 4209} |
| `chromeTabsProbedProfiles` | {'int': 4209} |
| `chromeUtilityPssKb` | {'int': 4209} |
| `desktopPssKb` | {'int': 4209} |
| `hostPssKb` | {'int': 4209} |
| `kind` | {'str': 4209} |
| `memAvailableKb` | {'int': 4209} |
| `memTotalKb` | {'int': 4209} |
| `otherPssKb` | {'int': 4209} |
| `processes` | {'int': 4209} |
| `pssFallbackProcesses` | {'int': 4209} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4209} |
| `boundedLogPssKb` | {'int': 4209} |
| `boxNodeOtherPssKb` | {'int': 4209} |
| `cookiePersistPssKb` | {'int': 4209} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4209} |
| `execDaemonWindowProcesses` | {'int': 4209} |
| `execDaemonWindowPssKb` | {'int': 4209} |
| `kind` | {'str': 4209} |
| `playwrightServerPssKb` | {'int': 4209} |
| `playwrightWorkerPssKb` | {'int': 4209} |
| `sandHostPssKb` | {'int': 4209} |
| `sessionSyncPssKb` | {'int': 4209} |
| `supervisorPssKb` | {'int': 4209} |
| `uaGovernorPssKb` | {'int': 4209} |
| `unrecognizedNodeProcesses` | {'int': 4209} |
| `unrecognizedNodePssKb` | {'int': 4209} |
| `webBotAuthPssKb` | {'int': 4209} |
| `windowRouterPssKb` | {'int': 4209} |
| `xfcePanelPssKb` | {'int': 4209} |
| `xvfbPssKb` | {'int': 4209} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 962} |
| `kind` | {'str': 962} |
| `source` | {'str': 962} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4209 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
