# sandbox_telemetry_parse — 2026-12-22 07:01:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7340182 lines=15918
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7163 |
| `process_role_sample` | 7163 |
| `store_fuse_start` | 1580 |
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
| `chromeBrowserPssKb` | {'int': 7163} |
| `chromeGpuPssKb` | {'int': 7163} |
| `chromeOtherPssKb` | {'int': 7163} |
| `chromeProcesses` | {'int': 7163} |
| `chromeProfiles` | {'int': 7163} |
| `chromeRendererMaxPssKb` | {'int': 7163} |
| `chromeRendererPssKb` | {'int': 7163} |
| `chromeRenderers` | {'int': 7163} |
| `chromeTabs` | {'int': 7163} |
| `chromeTabsProbedProfiles` | {'int': 7163} |
| `chromeUtilityPssKb` | {'int': 7163} |
| `desktopPssKb` | {'int': 7163} |
| `hostPssKb` | {'int': 7163} |
| `kind` | {'str': 7163} |
| `memAvailableKb` | {'int': 7163} |
| `memTotalKb` | {'int': 7163} |
| `otherPssKb` | {'int': 7163} |
| `processes` | {'int': 7163} |
| `pssFallbackProcesses` | {'int': 7163} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7163} |
| `boundedLogPssKb` | {'int': 7163} |
| `boxNodeOtherPssKb` | {'int': 7163} |
| `cookiePersistPssKb` | {'int': 7163} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7163} |
| `execDaemonWindowProcesses` | {'int': 7163} |
| `execDaemonWindowPssKb` | {'int': 7163} |
| `kind` | {'str': 7163} |
| `playwrightServerPssKb` | {'int': 7163} |
| `playwrightWorkerPssKb` | {'int': 7163} |
| `sandHostPssKb` | {'int': 7163} |
| `sessionSyncPssKb` | {'int': 7163} |
| `supervisorPssKb` | {'int': 7163} |
| `uaGovernorPssKb` | {'int': 7163} |
| `unrecognizedNodeProcesses` | {'int': 7163} |
| `unrecognizedNodePssKb` | {'int': 7163} |
| `webBotAuthPssKb` | {'int': 7163} |
| `windowRouterPssKb` | {'int': 7163} |
| `xfcePanelPssKb` | {'int': 7163} |
| `xvfbPssKb` | {'int': 7163} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1580} |
| `kind` | {'str': 1580} |
| `source` | {'str': 1580} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7163 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
