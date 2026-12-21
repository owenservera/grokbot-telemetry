# sandbox_telemetry_parse — 2026-12-21 23:57:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7044541 lines=15274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6874 |
| `process_role_sample` | 6874 |
| `store_fuse_start` | 1514 |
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
| `chromeBrowserPssKb` | {'int': 6874} |
| `chromeGpuPssKb` | {'int': 6874} |
| `chromeOtherPssKb` | {'int': 6874} |
| `chromeProcesses` | {'int': 6874} |
| `chromeProfiles` | {'int': 6874} |
| `chromeRendererMaxPssKb` | {'int': 6874} |
| `chromeRendererPssKb` | {'int': 6874} |
| `chromeRenderers` | {'int': 6874} |
| `chromeTabs` | {'int': 6874} |
| `chromeTabsProbedProfiles` | {'int': 6874} |
| `chromeUtilityPssKb` | {'int': 6874} |
| `desktopPssKb` | {'int': 6874} |
| `hostPssKb` | {'int': 6874} |
| `kind` | {'str': 6874} |
| `memAvailableKb` | {'int': 6874} |
| `memTotalKb` | {'int': 6874} |
| `otherPssKb` | {'int': 6874} |
| `processes` | {'int': 6874} |
| `pssFallbackProcesses` | {'int': 6874} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6874} |
| `boundedLogPssKb` | {'int': 6874} |
| `boxNodeOtherPssKb` | {'int': 6874} |
| `cookiePersistPssKb` | {'int': 6874} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6874} |
| `execDaemonWindowProcesses` | {'int': 6874} |
| `execDaemonWindowPssKb` | {'int': 6874} |
| `kind` | {'str': 6874} |
| `playwrightServerPssKb` | {'int': 6874} |
| `playwrightWorkerPssKb` | {'int': 6874} |
| `sandHostPssKb` | {'int': 6874} |
| `sessionSyncPssKb` | {'int': 6874} |
| `supervisorPssKb` | {'int': 6874} |
| `uaGovernorPssKb` | {'int': 6874} |
| `unrecognizedNodeProcesses` | {'int': 6874} |
| `unrecognizedNodePssKb` | {'int': 6874} |
| `webBotAuthPssKb` | {'int': 6874} |
| `windowRouterPssKb` | {'int': 6874} |
| `xfcePanelPssKb` | {'int': 6874} |
| `xvfbPssKb` | {'int': 6874} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1514} |
| `kind` | {'str': 1514} |
| `source` | {'str': 1514} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6874 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
