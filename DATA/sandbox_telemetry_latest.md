# sandbox_telemetry_parse — 2026-12-17 18:38:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5021538 lines=10899
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4896 |
| `process_role_sample` | 4896 |
| `store_fuse_start` | 1097 |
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
| `chromeBrowserPssKb` | {'int': 4896} |
| `chromeGpuPssKb` | {'int': 4896} |
| `chromeOtherPssKb` | {'int': 4896} |
| `chromeProcesses` | {'int': 4896} |
| `chromeProfiles` | {'int': 4896} |
| `chromeRendererMaxPssKb` | {'int': 4896} |
| `chromeRendererPssKb` | {'int': 4896} |
| `chromeRenderers` | {'int': 4896} |
| `chromeTabs` | {'int': 4896} |
| `chromeTabsProbedProfiles` | {'int': 4896} |
| `chromeUtilityPssKb` | {'int': 4896} |
| `desktopPssKb` | {'int': 4896} |
| `hostPssKb` | {'int': 4896} |
| `kind` | {'str': 4896} |
| `memAvailableKb` | {'int': 4896} |
| `memTotalKb` | {'int': 4896} |
| `otherPssKb` | {'int': 4896} |
| `processes` | {'int': 4896} |
| `pssFallbackProcesses` | {'int': 4896} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4896} |
| `boundedLogPssKb` | {'int': 4896} |
| `boxNodeOtherPssKb` | {'int': 4896} |
| `cookiePersistPssKb` | {'int': 4896} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4896} |
| `execDaemonWindowProcesses` | {'int': 4896} |
| `execDaemonWindowPssKb` | {'int': 4896} |
| `kind` | {'str': 4896} |
| `playwrightServerPssKb` | {'int': 4896} |
| `playwrightWorkerPssKb` | {'int': 4896} |
| `sandHostPssKb` | {'int': 4896} |
| `sessionSyncPssKb` | {'int': 4896} |
| `supervisorPssKb` | {'int': 4896} |
| `uaGovernorPssKb` | {'int': 4896} |
| `unrecognizedNodeProcesses` | {'int': 4896} |
| `unrecognizedNodePssKb` | {'int': 4896} |
| `webBotAuthPssKb` | {'int': 4896} |
| `windowRouterPssKb` | {'int': 4896} |
| `xfcePanelPssKb` | {'int': 4896} |
| `xvfbPssKb` | {'int': 4896} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1097} |
| `kind` | {'str': 1097} |
| `source` | {'str': 1097} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4896 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
