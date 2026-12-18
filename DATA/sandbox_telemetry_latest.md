# sandbox_telemetry_parse — 2026-12-18 23:22:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6243693 lines=13549
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6090 |
| `process_role_sample` | 6090 |
| `store_fuse_start` | 1359 |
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
| `chromeBrowserPssKb` | {'int': 6090} |
| `chromeGpuPssKb` | {'int': 6090} |
| `chromeOtherPssKb` | {'int': 6090} |
| `chromeProcesses` | {'int': 6090} |
| `chromeProfiles` | {'int': 6090} |
| `chromeRendererMaxPssKb` | {'int': 6090} |
| `chromeRendererPssKb` | {'int': 6090} |
| `chromeRenderers` | {'int': 6090} |
| `chromeTabs` | {'int': 6090} |
| `chromeTabsProbedProfiles` | {'int': 6090} |
| `chromeUtilityPssKb` | {'int': 6090} |
| `desktopPssKb` | {'int': 6090} |
| `hostPssKb` | {'int': 6090} |
| `kind` | {'str': 6090} |
| `memAvailableKb` | {'int': 6090} |
| `memTotalKb` | {'int': 6090} |
| `otherPssKb` | {'int': 6090} |
| `processes` | {'int': 6090} |
| `pssFallbackProcesses` | {'int': 6090} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6090} |
| `boundedLogPssKb` | {'int': 6090} |
| `boxNodeOtherPssKb` | {'int': 6090} |
| `cookiePersistPssKb` | {'int': 6090} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6090} |
| `execDaemonWindowProcesses` | {'int': 6090} |
| `execDaemonWindowPssKb` | {'int': 6090} |
| `kind` | {'str': 6090} |
| `playwrightServerPssKb` | {'int': 6090} |
| `playwrightWorkerPssKb` | {'int': 6090} |
| `sandHostPssKb` | {'int': 6090} |
| `sessionSyncPssKb` | {'int': 6090} |
| `supervisorPssKb` | {'int': 6090} |
| `uaGovernorPssKb` | {'int': 6090} |
| `unrecognizedNodeProcesses` | {'int': 6090} |
| `unrecognizedNodePssKb` | {'int': 6090} |
| `webBotAuthPssKb` | {'int': 6090} |
| `windowRouterPssKb` | {'int': 6090} |
| `xfcePanelPssKb` | {'int': 6090} |
| `xvfbPssKb` | {'int': 6090} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1359} |
| `kind` | {'str': 1359} |
| `source` | {'str': 1359} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6090 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
