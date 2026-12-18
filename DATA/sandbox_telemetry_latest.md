# sandbox_telemetry_parse — 2026-12-18 21:42:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6170158 lines=13390
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6018 |
| `process_role_sample` | 6018 |
| `store_fuse_start` | 1344 |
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
| `chromeBrowserPssKb` | {'int': 6018} |
| `chromeGpuPssKb` | {'int': 6018} |
| `chromeOtherPssKb` | {'int': 6018} |
| `chromeProcesses` | {'int': 6018} |
| `chromeProfiles` | {'int': 6018} |
| `chromeRendererMaxPssKb` | {'int': 6018} |
| `chromeRendererPssKb` | {'int': 6018} |
| `chromeRenderers` | {'int': 6018} |
| `chromeTabs` | {'int': 6018} |
| `chromeTabsProbedProfiles` | {'int': 6018} |
| `chromeUtilityPssKb` | {'int': 6018} |
| `desktopPssKb` | {'int': 6018} |
| `hostPssKb` | {'int': 6018} |
| `kind` | {'str': 6018} |
| `memAvailableKb` | {'int': 6018} |
| `memTotalKb` | {'int': 6018} |
| `otherPssKb` | {'int': 6018} |
| `processes` | {'int': 6018} |
| `pssFallbackProcesses` | {'int': 6018} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6018} |
| `boundedLogPssKb` | {'int': 6018} |
| `boxNodeOtherPssKb` | {'int': 6018} |
| `cookiePersistPssKb` | {'int': 6018} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6018} |
| `execDaemonWindowProcesses` | {'int': 6018} |
| `execDaemonWindowPssKb` | {'int': 6018} |
| `kind` | {'str': 6018} |
| `playwrightServerPssKb` | {'int': 6018} |
| `playwrightWorkerPssKb` | {'int': 6018} |
| `sandHostPssKb` | {'int': 6018} |
| `sessionSyncPssKb` | {'int': 6018} |
| `supervisorPssKb` | {'int': 6018} |
| `uaGovernorPssKb` | {'int': 6018} |
| `unrecognizedNodeProcesses` | {'int': 6018} |
| `unrecognizedNodePssKb` | {'int': 6018} |
| `webBotAuthPssKb` | {'int': 6018} |
| `windowRouterPssKb` | {'int': 6018} |
| `xfcePanelPssKb` | {'int': 6018} |
| `xvfbPssKb` | {'int': 6018} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1344} |
| `kind` | {'str': 1344} |
| `source` | {'str': 1344} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6018 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
