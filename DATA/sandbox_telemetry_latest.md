# sandbox_telemetry_parse — 2026-12-22 01:24:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7100827 lines=15397
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6929 |
| `process_role_sample` | 6929 |
| `store_fuse_start` | 1527 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6929} |
| `chromeGpuPssKb` | {'int': 6929} |
| `chromeOtherPssKb` | {'int': 6929} |
| `chromeProcesses` | {'int': 6929} |
| `chromeProfiles` | {'int': 6929} |
| `chromeRendererMaxPssKb` | {'int': 6929} |
| `chromeRendererPssKb` | {'int': 6929} |
| `chromeRenderers` | {'int': 6929} |
| `chromeTabs` | {'int': 6929} |
| `chromeTabsProbedProfiles` | {'int': 6929} |
| `chromeUtilityPssKb` | {'int': 6929} |
| `desktopPssKb` | {'int': 6929} |
| `hostPssKb` | {'int': 6929} |
| `kind` | {'str': 6929} |
| `memAvailableKb` | {'int': 6929} |
| `memTotalKb` | {'int': 6929} |
| `otherPssKb` | {'int': 6929} |
| `processes` | {'int': 6929} |
| `pssFallbackProcesses` | {'int': 6929} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6929} |
| `boundedLogPssKb` | {'int': 6929} |
| `boxNodeOtherPssKb` | {'int': 6929} |
| `cookiePersistPssKb` | {'int': 6929} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6929} |
| `execDaemonWindowProcesses` | {'int': 6929} |
| `execDaemonWindowPssKb` | {'int': 6929} |
| `kind` | {'str': 6929} |
| `playwrightServerPssKb` | {'int': 6929} |
| `playwrightWorkerPssKb` | {'int': 6929} |
| `sandHostPssKb` | {'int': 6929} |
| `sessionSyncPssKb` | {'int': 6929} |
| `supervisorPssKb` | {'int': 6929} |
| `uaGovernorPssKb` | {'int': 6929} |
| `unrecognizedNodeProcesses` | {'int': 6929} |
| `unrecognizedNodePssKb` | {'int': 6929} |
| `webBotAuthPssKb` | {'int': 6929} |
| `windowRouterPssKb` | {'int': 6929} |
| `xfcePanelPssKb` | {'int': 6929} |
| `xvfbPssKb` | {'int': 6929} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1527} |
| `kind` | {'str': 1527} |
| `source` | {'str': 1527} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6929 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
