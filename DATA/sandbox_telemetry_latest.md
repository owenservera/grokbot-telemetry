# sandbox_telemetry_parse — 2026-12-18 05:12:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5480588 lines=11889
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5344 |
| `process_role_sample` | 5344 |
| `store_fuse_start` | 1191 |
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
| `chromeBrowserPssKb` | {'int': 5344} |
| `chromeGpuPssKb` | {'int': 5344} |
| `chromeOtherPssKb` | {'int': 5344} |
| `chromeProcesses` | {'int': 5344} |
| `chromeProfiles` | {'int': 5344} |
| `chromeRendererMaxPssKb` | {'int': 5344} |
| `chromeRendererPssKb` | {'int': 5344} |
| `chromeRenderers` | {'int': 5344} |
| `chromeTabs` | {'int': 5344} |
| `chromeTabsProbedProfiles` | {'int': 5344} |
| `chromeUtilityPssKb` | {'int': 5344} |
| `desktopPssKb` | {'int': 5344} |
| `hostPssKb` | {'int': 5344} |
| `kind` | {'str': 5344} |
| `memAvailableKb` | {'int': 5344} |
| `memTotalKb` | {'int': 5344} |
| `otherPssKb` | {'int': 5344} |
| `processes` | {'int': 5344} |
| `pssFallbackProcesses` | {'int': 5344} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5344} |
| `boundedLogPssKb` | {'int': 5344} |
| `boxNodeOtherPssKb` | {'int': 5344} |
| `cookiePersistPssKb` | {'int': 5344} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5344} |
| `execDaemonWindowProcesses` | {'int': 5344} |
| `execDaemonWindowPssKb` | {'int': 5344} |
| `kind` | {'str': 5344} |
| `playwrightServerPssKb` | {'int': 5344} |
| `playwrightWorkerPssKb` | {'int': 5344} |
| `sandHostPssKb` | {'int': 5344} |
| `sessionSyncPssKb` | {'int': 5344} |
| `supervisorPssKb` | {'int': 5344} |
| `uaGovernorPssKb` | {'int': 5344} |
| `unrecognizedNodeProcesses` | {'int': 5344} |
| `unrecognizedNodePssKb` | {'int': 5344} |
| `webBotAuthPssKb` | {'int': 5344} |
| `windowRouterPssKb` | {'int': 5344} |
| `xfcePanelPssKb` | {'int': 5344} |
| `xvfbPssKb` | {'int': 5344} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1191} |
| `kind` | {'str': 1191} |
| `source` | {'str': 1191} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5344 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
