# sandbox_telemetry_parse — 2026-12-18 22:49:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6221121 lines=13499
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6068 |
| `process_role_sample` | 6068 |
| `store_fuse_start` | 1353 |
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
| `chromeBrowserPssKb` | {'int': 6068} |
| `chromeGpuPssKb` | {'int': 6068} |
| `chromeOtherPssKb` | {'int': 6068} |
| `chromeProcesses` | {'int': 6068} |
| `chromeProfiles` | {'int': 6068} |
| `chromeRendererMaxPssKb` | {'int': 6068} |
| `chromeRendererPssKb` | {'int': 6068} |
| `chromeRenderers` | {'int': 6068} |
| `chromeTabs` | {'int': 6068} |
| `chromeTabsProbedProfiles` | {'int': 6068} |
| `chromeUtilityPssKb` | {'int': 6068} |
| `desktopPssKb` | {'int': 6068} |
| `hostPssKb` | {'int': 6068} |
| `kind` | {'str': 6068} |
| `memAvailableKb` | {'int': 6068} |
| `memTotalKb` | {'int': 6068} |
| `otherPssKb` | {'int': 6068} |
| `processes` | {'int': 6068} |
| `pssFallbackProcesses` | {'int': 6068} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6068} |
| `boundedLogPssKb` | {'int': 6068} |
| `boxNodeOtherPssKb` | {'int': 6068} |
| `cookiePersistPssKb` | {'int': 6068} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6068} |
| `execDaemonWindowProcesses` | {'int': 6068} |
| `execDaemonWindowPssKb` | {'int': 6068} |
| `kind` | {'str': 6068} |
| `playwrightServerPssKb` | {'int': 6068} |
| `playwrightWorkerPssKb` | {'int': 6068} |
| `sandHostPssKb` | {'int': 6068} |
| `sessionSyncPssKb` | {'int': 6068} |
| `supervisorPssKb` | {'int': 6068} |
| `uaGovernorPssKb` | {'int': 6068} |
| `unrecognizedNodeProcesses` | {'int': 6068} |
| `unrecognizedNodePssKb` | {'int': 6068} |
| `webBotAuthPssKb` | {'int': 6068} |
| `windowRouterPssKb` | {'int': 6068} |
| `xfcePanelPssKb` | {'int': 6068} |
| `xvfbPssKb` | {'int': 6068} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1353} |
| `kind` | {'str': 1353} |
| `source` | {'str': 1353} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6068 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
