# sandbox_telemetry_parse — 2026-12-18 07:46:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5594020 lines=12135
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5455 |
| `process_role_sample` | 5455 |
| `store_fuse_start` | 1215 |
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
| `chromeBrowserPssKb` | {'int': 5455} |
| `chromeGpuPssKb` | {'int': 5455} |
| `chromeOtherPssKb` | {'int': 5455} |
| `chromeProcesses` | {'int': 5455} |
| `chromeProfiles` | {'int': 5455} |
| `chromeRendererMaxPssKb` | {'int': 5455} |
| `chromeRendererPssKb` | {'int': 5455} |
| `chromeRenderers` | {'int': 5455} |
| `chromeTabs` | {'int': 5455} |
| `chromeTabsProbedProfiles` | {'int': 5455} |
| `chromeUtilityPssKb` | {'int': 5455} |
| `desktopPssKb` | {'int': 5455} |
| `hostPssKb` | {'int': 5455} |
| `kind` | {'str': 5455} |
| `memAvailableKb` | {'int': 5455} |
| `memTotalKb` | {'int': 5455} |
| `otherPssKb` | {'int': 5455} |
| `processes` | {'int': 5455} |
| `pssFallbackProcesses` | {'int': 5455} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5455} |
| `boundedLogPssKb` | {'int': 5455} |
| `boxNodeOtherPssKb` | {'int': 5455} |
| `cookiePersistPssKb` | {'int': 5455} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5455} |
| `execDaemonWindowProcesses` | {'int': 5455} |
| `execDaemonWindowPssKb` | {'int': 5455} |
| `kind` | {'str': 5455} |
| `playwrightServerPssKb` | {'int': 5455} |
| `playwrightWorkerPssKb` | {'int': 5455} |
| `sandHostPssKb` | {'int': 5455} |
| `sessionSyncPssKb` | {'int': 5455} |
| `supervisorPssKb` | {'int': 5455} |
| `uaGovernorPssKb` | {'int': 5455} |
| `unrecognizedNodeProcesses` | {'int': 5455} |
| `unrecognizedNodePssKb` | {'int': 5455} |
| `webBotAuthPssKb` | {'int': 5455} |
| `windowRouterPssKb` | {'int': 5455} |
| `xfcePanelPssKb` | {'int': 5455} |
| `xvfbPssKb` | {'int': 5455} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1215} |
| `kind` | {'str': 1215} |
| `source` | {'str': 1215} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5455 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
