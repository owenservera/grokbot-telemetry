# sandbox_telemetry_parse — 2026-12-15 17:27:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2796343 lines=6137
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2727 |
| `process_role_sample` | 2727 |
| `store_fuse_start` | 673 |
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
| `chromeBrowserPssKb` | {'int': 2727} |
| `chromeGpuPssKb` | {'int': 2727} |
| `chromeOtherPssKb` | {'int': 2727} |
| `chromeProcesses` | {'int': 2727} |
| `chromeProfiles` | {'int': 2727} |
| `chromeRendererMaxPssKb` | {'int': 2727} |
| `chromeRendererPssKb` | {'int': 2727} |
| `chromeRenderers` | {'int': 2727} |
| `chromeTabs` | {'int': 2727} |
| `chromeTabsProbedProfiles` | {'int': 2727} |
| `chromeUtilityPssKb` | {'int': 2727} |
| `desktopPssKb` | {'int': 2727} |
| `hostPssKb` | {'int': 2727} |
| `kind` | {'str': 2727} |
| `memAvailableKb` | {'int': 2727} |
| `memTotalKb` | {'int': 2727} |
| `otherPssKb` | {'int': 2727} |
| `processes` | {'int': 2727} |
| `pssFallbackProcesses` | {'int': 2727} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2727} |
| `boundedLogPssKb` | {'int': 2727} |
| `boxNodeOtherPssKb` | {'int': 2727} |
| `cookiePersistPssKb` | {'int': 2727} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2727} |
| `execDaemonWindowProcesses` | {'int': 2727} |
| `execDaemonWindowPssKb` | {'int': 2727} |
| `kind` | {'str': 2727} |
| `playwrightServerPssKb` | {'int': 2727} |
| `playwrightWorkerPssKb` | {'int': 2727} |
| `sandHostPssKb` | {'int': 2727} |
| `sessionSyncPssKb` | {'int': 2727} |
| `supervisorPssKb` | {'int': 2727} |
| `uaGovernorPssKb` | {'int': 2727} |
| `unrecognizedNodeProcesses` | {'int': 2727} |
| `unrecognizedNodePssKb` | {'int': 2727} |
| `webBotAuthPssKb` | {'int': 2727} |
| `windowRouterPssKb` | {'int': 2727} |
| `xfcePanelPssKb` | {'int': 2727} |
| `xvfbPssKb` | {'int': 2727} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 673} |
| `kind` | {'str': 673} |
| `source` | {'str': 673} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2727 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
