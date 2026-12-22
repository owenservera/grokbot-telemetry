# sandbox_telemetry_parse — 2026-12-23 00:17:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8024192 lines=17414
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7827 |
| `process_role_sample` | 7827 |
| `store_fuse_start` | 1748 |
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
| `chromeBrowserPssKb` | {'int': 7827} |
| `chromeGpuPssKb` | {'int': 7827} |
| `chromeOtherPssKb` | {'int': 7827} |
| `chromeProcesses` | {'int': 7827} |
| `chromeProfiles` | {'int': 7827} |
| `chromeRendererMaxPssKb` | {'int': 7827} |
| `chromeRendererPssKb` | {'int': 7827} |
| `chromeRenderers` | {'int': 7827} |
| `chromeTabs` | {'int': 7827} |
| `chromeTabsProbedProfiles` | {'int': 7827} |
| `chromeUtilityPssKb` | {'int': 7827} |
| `desktopPssKb` | {'int': 7827} |
| `hostPssKb` | {'int': 7827} |
| `kind` | {'str': 7827} |
| `memAvailableKb` | {'int': 7827} |
| `memTotalKb` | {'int': 7827} |
| `otherPssKb` | {'int': 7827} |
| `processes` | {'int': 7827} |
| `pssFallbackProcesses` | {'int': 7827} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7827} |
| `boundedLogPssKb` | {'int': 7827} |
| `boxNodeOtherPssKb` | {'int': 7827} |
| `cookiePersistPssKb` | {'int': 7827} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7827} |
| `execDaemonWindowProcesses` | {'int': 7827} |
| `execDaemonWindowPssKb` | {'int': 7827} |
| `kind` | {'str': 7827} |
| `playwrightServerPssKb` | {'int': 7827} |
| `playwrightWorkerPssKb` | {'int': 7827} |
| `sandHostPssKb` | {'int': 7827} |
| `sessionSyncPssKb` | {'int': 7827} |
| `supervisorPssKb` | {'int': 7827} |
| `uaGovernorPssKb` | {'int': 7827} |
| `unrecognizedNodeProcesses` | {'int': 7827} |
| `unrecognizedNodePssKb` | {'int': 7827} |
| `webBotAuthPssKb` | {'int': 7827} |
| `windowRouterPssKb` | {'int': 7827} |
| `xfcePanelPssKb` | {'int': 7827} |
| `xvfbPssKb` | {'int': 7827} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1748} |
| `kind` | {'str': 1748} |
| `source` | {'str': 1748} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7827 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
