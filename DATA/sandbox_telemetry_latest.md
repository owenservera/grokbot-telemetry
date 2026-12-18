# sandbox_telemetry_parse — 2026-12-19 00:52:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6307165 lines=13688
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6152 |
| `process_role_sample` | 6152 |
| `store_fuse_start` | 1374 |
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
| `chromeBrowserPssKb` | {'int': 6152} |
| `chromeGpuPssKb` | {'int': 6152} |
| `chromeOtherPssKb` | {'int': 6152} |
| `chromeProcesses` | {'int': 6152} |
| `chromeProfiles` | {'int': 6152} |
| `chromeRendererMaxPssKb` | {'int': 6152} |
| `chromeRendererPssKb` | {'int': 6152} |
| `chromeRenderers` | {'int': 6152} |
| `chromeTabs` | {'int': 6152} |
| `chromeTabsProbedProfiles` | {'int': 6152} |
| `chromeUtilityPssKb` | {'int': 6152} |
| `desktopPssKb` | {'int': 6152} |
| `hostPssKb` | {'int': 6152} |
| `kind` | {'str': 6152} |
| `memAvailableKb` | {'int': 6152} |
| `memTotalKb` | {'int': 6152} |
| `otherPssKb` | {'int': 6152} |
| `processes` | {'int': 6152} |
| `pssFallbackProcesses` | {'int': 6152} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6152} |
| `boundedLogPssKb` | {'int': 6152} |
| `boxNodeOtherPssKb` | {'int': 6152} |
| `cookiePersistPssKb` | {'int': 6152} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6152} |
| `execDaemonWindowProcesses` | {'int': 6152} |
| `execDaemonWindowPssKb` | {'int': 6152} |
| `kind` | {'str': 6152} |
| `playwrightServerPssKb` | {'int': 6152} |
| `playwrightWorkerPssKb` | {'int': 6152} |
| `sandHostPssKb` | {'int': 6152} |
| `sessionSyncPssKb` | {'int': 6152} |
| `supervisorPssKb` | {'int': 6152} |
| `uaGovernorPssKb` | {'int': 6152} |
| `unrecognizedNodeProcesses` | {'int': 6152} |
| `unrecognizedNodePssKb` | {'int': 6152} |
| `webBotAuthPssKb` | {'int': 6152} |
| `windowRouterPssKb` | {'int': 6152} |
| `xfcePanelPssKb` | {'int': 6152} |
| `xvfbPssKb` | {'int': 6152} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1374} |
| `kind` | {'str': 1374} |
| `source` | {'str': 1374} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6152 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
