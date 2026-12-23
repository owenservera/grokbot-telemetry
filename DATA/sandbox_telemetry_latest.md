# sandbox_telemetry_parse — 2026-12-23 02:21:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8109537 lines=17599
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7910 |
| `process_role_sample` | 7910 |
| `store_fuse_start` | 1767 |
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
| `chromeBrowserPssKb` | {'int': 7910} |
| `chromeGpuPssKb` | {'int': 7910} |
| `chromeOtherPssKb` | {'int': 7910} |
| `chromeProcesses` | {'int': 7910} |
| `chromeProfiles` | {'int': 7910} |
| `chromeRendererMaxPssKb` | {'int': 7910} |
| `chromeRendererPssKb` | {'int': 7910} |
| `chromeRenderers` | {'int': 7910} |
| `chromeTabs` | {'int': 7910} |
| `chromeTabsProbedProfiles` | {'int': 7910} |
| `chromeUtilityPssKb` | {'int': 7910} |
| `desktopPssKb` | {'int': 7910} |
| `hostPssKb` | {'int': 7910} |
| `kind` | {'str': 7910} |
| `memAvailableKb` | {'int': 7910} |
| `memTotalKb` | {'int': 7910} |
| `otherPssKb` | {'int': 7910} |
| `processes` | {'int': 7910} |
| `pssFallbackProcesses` | {'int': 7910} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7910} |
| `boundedLogPssKb` | {'int': 7910} |
| `boxNodeOtherPssKb` | {'int': 7910} |
| `cookiePersistPssKb` | {'int': 7910} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7910} |
| `execDaemonWindowProcesses` | {'int': 7910} |
| `execDaemonWindowPssKb` | {'int': 7910} |
| `kind` | {'str': 7910} |
| `playwrightServerPssKb` | {'int': 7910} |
| `playwrightWorkerPssKb` | {'int': 7910} |
| `sandHostPssKb` | {'int': 7910} |
| `sessionSyncPssKb` | {'int': 7910} |
| `supervisorPssKb` | {'int': 7910} |
| `uaGovernorPssKb` | {'int': 7910} |
| `unrecognizedNodeProcesses` | {'int': 7910} |
| `unrecognizedNodePssKb` | {'int': 7910} |
| `webBotAuthPssKb` | {'int': 7910} |
| `windowRouterPssKb` | {'int': 7910} |
| `xfcePanelPssKb` | {'int': 7910} |
| `xvfbPssKb` | {'int': 7910} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1767} |
| `kind` | {'str': 1767} |
| `source` | {'str': 1767} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7910 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
