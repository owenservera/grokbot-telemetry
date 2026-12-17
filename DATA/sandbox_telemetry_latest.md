# sandbox_telemetry_parse — 2026-12-17 08:03:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4530311 lines=9849
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4417 |
| `process_role_sample` | 4417 |
| `store_fuse_start` | 1005 |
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
| `chromeBrowserPssKb` | {'int': 4417} |
| `chromeGpuPssKb` | {'int': 4417} |
| `chromeOtherPssKb` | {'int': 4417} |
| `chromeProcesses` | {'int': 4417} |
| `chromeProfiles` | {'int': 4417} |
| `chromeRendererMaxPssKb` | {'int': 4417} |
| `chromeRendererPssKb` | {'int': 4417} |
| `chromeRenderers` | {'int': 4417} |
| `chromeTabs` | {'int': 4417} |
| `chromeTabsProbedProfiles` | {'int': 4417} |
| `chromeUtilityPssKb` | {'int': 4417} |
| `desktopPssKb` | {'int': 4417} |
| `hostPssKb` | {'int': 4417} |
| `kind` | {'str': 4417} |
| `memAvailableKb` | {'int': 4417} |
| `memTotalKb` | {'int': 4417} |
| `otherPssKb` | {'int': 4417} |
| `processes` | {'int': 4417} |
| `pssFallbackProcesses` | {'int': 4417} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4417} |
| `boundedLogPssKb` | {'int': 4417} |
| `boxNodeOtherPssKb` | {'int': 4417} |
| `cookiePersistPssKb` | {'int': 4417} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4417} |
| `execDaemonWindowProcesses` | {'int': 4417} |
| `execDaemonWindowPssKb` | {'int': 4417} |
| `kind` | {'str': 4417} |
| `playwrightServerPssKb` | {'int': 4417} |
| `playwrightWorkerPssKb` | {'int': 4417} |
| `sandHostPssKb` | {'int': 4417} |
| `sessionSyncPssKb` | {'int': 4417} |
| `supervisorPssKb` | {'int': 4417} |
| `uaGovernorPssKb` | {'int': 4417} |
| `unrecognizedNodeProcesses` | {'int': 4417} |
| `unrecognizedNodePssKb` | {'int': 4417} |
| `webBotAuthPssKb` | {'int': 4417} |
| `windowRouterPssKb` | {'int': 4417} |
| `xfcePanelPssKb` | {'int': 4417} |
| `xvfbPssKb` | {'int': 4417} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1005} |
| `kind` | {'str': 1005} |
| `source` | {'str': 1005} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4417 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
