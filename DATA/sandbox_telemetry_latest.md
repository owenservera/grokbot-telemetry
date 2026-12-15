# sandbox_telemetry_parse — 2026-12-15 11:47:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2557502 lines=5614
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2495 |
| `process_role_sample` | 2495 |
| `store_fuse_start` | 616 |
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
| `chromeBrowserPssKb` | {'int': 2495} |
| `chromeGpuPssKb` | {'int': 2495} |
| `chromeOtherPssKb` | {'int': 2495} |
| `chromeProcesses` | {'int': 2495} |
| `chromeProfiles` | {'int': 2495} |
| `chromeRendererMaxPssKb` | {'int': 2495} |
| `chromeRendererPssKb` | {'int': 2495} |
| `chromeRenderers` | {'int': 2495} |
| `chromeTabs` | {'int': 2495} |
| `chromeTabsProbedProfiles` | {'int': 2495} |
| `chromeUtilityPssKb` | {'int': 2495} |
| `desktopPssKb` | {'int': 2495} |
| `hostPssKb` | {'int': 2495} |
| `kind` | {'str': 2495} |
| `memAvailableKb` | {'int': 2495} |
| `memTotalKb` | {'int': 2495} |
| `otherPssKb` | {'int': 2495} |
| `processes` | {'int': 2495} |
| `pssFallbackProcesses` | {'int': 2495} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2495} |
| `boundedLogPssKb` | {'int': 2495} |
| `boxNodeOtherPssKb` | {'int': 2495} |
| `cookiePersistPssKb` | {'int': 2495} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2495} |
| `execDaemonWindowProcesses` | {'int': 2495} |
| `execDaemonWindowPssKb` | {'int': 2495} |
| `kind` | {'str': 2495} |
| `playwrightServerPssKb` | {'int': 2495} |
| `playwrightWorkerPssKb` | {'int': 2495} |
| `sandHostPssKb` | {'int': 2495} |
| `sessionSyncPssKb` | {'int': 2495} |
| `supervisorPssKb` | {'int': 2495} |
| `uaGovernorPssKb` | {'int': 2495} |
| `unrecognizedNodeProcesses` | {'int': 2495} |
| `unrecognizedNodePssKb` | {'int': 2495} |
| `webBotAuthPssKb` | {'int': 2495} |
| `windowRouterPssKb` | {'int': 2495} |
| `xfcePanelPssKb` | {'int': 2495} |
| `xvfbPssKb` | {'int': 2495} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 616} |
| `kind` | {'str': 616} |
| `source` | {'str': 616} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2495 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
