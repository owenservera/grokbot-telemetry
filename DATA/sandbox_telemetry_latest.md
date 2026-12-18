# sandbox_telemetry_parse — 2026-12-18 23:17:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6238664 lines=13539
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6085 |
| `process_role_sample` | 6085 |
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
| `chromeBrowserPssKb` | {'int': 6085} |
| `chromeGpuPssKb` | {'int': 6085} |
| `chromeOtherPssKb` | {'int': 6085} |
| `chromeProcesses` | {'int': 6085} |
| `chromeProfiles` | {'int': 6085} |
| `chromeRendererMaxPssKb` | {'int': 6085} |
| `chromeRendererPssKb` | {'int': 6085} |
| `chromeRenderers` | {'int': 6085} |
| `chromeTabs` | {'int': 6085} |
| `chromeTabsProbedProfiles` | {'int': 6085} |
| `chromeUtilityPssKb` | {'int': 6085} |
| `desktopPssKb` | {'int': 6085} |
| `hostPssKb` | {'int': 6085} |
| `kind` | {'str': 6085} |
| `memAvailableKb` | {'int': 6085} |
| `memTotalKb` | {'int': 6085} |
| `otherPssKb` | {'int': 6085} |
| `processes` | {'int': 6085} |
| `pssFallbackProcesses` | {'int': 6085} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6085} |
| `boundedLogPssKb` | {'int': 6085} |
| `boxNodeOtherPssKb` | {'int': 6085} |
| `cookiePersistPssKb` | {'int': 6085} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6085} |
| `execDaemonWindowProcesses` | {'int': 6085} |
| `execDaemonWindowPssKb` | {'int': 6085} |
| `kind` | {'str': 6085} |
| `playwrightServerPssKb` | {'int': 6085} |
| `playwrightWorkerPssKb` | {'int': 6085} |
| `sandHostPssKb` | {'int': 6085} |
| `sessionSyncPssKb` | {'int': 6085} |
| `supervisorPssKb` | {'int': 6085} |
| `uaGovernorPssKb` | {'int': 6085} |
| `unrecognizedNodeProcesses` | {'int': 6085} |
| `unrecognizedNodePssKb` | {'int': 6085} |
| `webBotAuthPssKb` | {'int': 6085} |
| `windowRouterPssKb` | {'int': 6085} |
| `xfcePanelPssKb` | {'int': 6085} |
| `xvfbPssKb` | {'int': 6085} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1359} |
| `kind` | {'str': 1359} |
| `source` | {'str': 1359} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6085 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
