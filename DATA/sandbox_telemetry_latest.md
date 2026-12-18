# sandbox_telemetry_parse — 2026-12-18 18:58:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6056870 lines=13146
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5907 |
| `process_role_sample` | 5907 |
| `store_fuse_start` | 1322 |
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
| `chromeBrowserPssKb` | {'int': 5907} |
| `chromeGpuPssKb` | {'int': 5907} |
| `chromeOtherPssKb` | {'int': 5907} |
| `chromeProcesses` | {'int': 5907} |
| `chromeProfiles` | {'int': 5907} |
| `chromeRendererMaxPssKb` | {'int': 5907} |
| `chromeRendererPssKb` | {'int': 5907} |
| `chromeRenderers` | {'int': 5907} |
| `chromeTabs` | {'int': 5907} |
| `chromeTabsProbedProfiles` | {'int': 5907} |
| `chromeUtilityPssKb` | {'int': 5907} |
| `desktopPssKb` | {'int': 5907} |
| `hostPssKb` | {'int': 5907} |
| `kind` | {'str': 5907} |
| `memAvailableKb` | {'int': 5907} |
| `memTotalKb` | {'int': 5907} |
| `otherPssKb` | {'int': 5907} |
| `processes` | {'int': 5907} |
| `pssFallbackProcesses` | {'int': 5907} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5907} |
| `boundedLogPssKb` | {'int': 5907} |
| `boxNodeOtherPssKb` | {'int': 5907} |
| `cookiePersistPssKb` | {'int': 5907} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5907} |
| `execDaemonWindowProcesses` | {'int': 5907} |
| `execDaemonWindowPssKb` | {'int': 5907} |
| `kind` | {'str': 5907} |
| `playwrightServerPssKb` | {'int': 5907} |
| `playwrightWorkerPssKb` | {'int': 5907} |
| `sandHostPssKb` | {'int': 5907} |
| `sessionSyncPssKb` | {'int': 5907} |
| `supervisorPssKb` | {'int': 5907} |
| `uaGovernorPssKb` | {'int': 5907} |
| `unrecognizedNodeProcesses` | {'int': 5907} |
| `unrecognizedNodePssKb` | {'int': 5907} |
| `webBotAuthPssKb` | {'int': 5907} |
| `windowRouterPssKb` | {'int': 5907} |
| `xfcePanelPssKb` | {'int': 5907} |
| `xvfbPssKb` | {'int': 5907} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1322} |
| `kind` | {'str': 1322} |
| `source` | {'str': 1322} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5907 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
