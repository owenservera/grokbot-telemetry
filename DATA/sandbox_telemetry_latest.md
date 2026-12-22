# sandbox_telemetry_parse — 2026-12-22 16:50:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7730439 lines=16770
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7542 |
| `process_role_sample` | 7542 |
| `store_fuse_start` | 1674 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7542} |
| `chromeGpuPssKb` | {'int': 7542} |
| `chromeOtherPssKb` | {'int': 7542} |
| `chromeProcesses` | {'int': 7542} |
| `chromeProfiles` | {'int': 7542} |
| `chromeRendererMaxPssKb` | {'int': 7542} |
| `chromeRendererPssKb` | {'int': 7542} |
| `chromeRenderers` | {'int': 7542} |
| `chromeTabs` | {'int': 7542} |
| `chromeTabsProbedProfiles` | {'int': 7542} |
| `chromeUtilityPssKb` | {'int': 7542} |
| `desktopPssKb` | {'int': 7542} |
| `hostPssKb` | {'int': 7542} |
| `kind` | {'str': 7542} |
| `memAvailableKb` | {'int': 7542} |
| `memTotalKb` | {'int': 7542} |
| `otherPssKb` | {'int': 7542} |
| `processes` | {'int': 7542} |
| `pssFallbackProcesses` | {'int': 7542} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7542} |
| `boundedLogPssKb` | {'int': 7542} |
| `boxNodeOtherPssKb` | {'int': 7542} |
| `cookiePersistPssKb` | {'int': 7542} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7542} |
| `execDaemonWindowProcesses` | {'int': 7542} |
| `execDaemonWindowPssKb` | {'int': 7542} |
| `kind` | {'str': 7542} |
| `playwrightServerPssKb` | {'int': 7542} |
| `playwrightWorkerPssKb` | {'int': 7542} |
| `sandHostPssKb` | {'int': 7542} |
| `sessionSyncPssKb` | {'int': 7542} |
| `supervisorPssKb` | {'int': 7542} |
| `uaGovernorPssKb` | {'int': 7542} |
| `unrecognizedNodeProcesses` | {'int': 7542} |
| `unrecognizedNodePssKb` | {'int': 7542} |
| `webBotAuthPssKb` | {'int': 7542} |
| `windowRouterPssKb` | {'int': 7542} |
| `xfcePanelPssKb` | {'int': 7542} |
| `xvfbPssKb` | {'int': 7542} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1674} |
| `kind` | {'str': 1674} |
| `source` | {'str': 1674} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7542 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
