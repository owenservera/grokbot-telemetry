# sandbox_telemetry_parse — 2026-12-22 22:43:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7964354 lines=17282
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7769 |
| `process_role_sample` | 7769 |
| `store_fuse_start` | 1732 |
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
| `chromeBrowserPssKb` | {'int': 7769} |
| `chromeGpuPssKb` | {'int': 7769} |
| `chromeOtherPssKb` | {'int': 7769} |
| `chromeProcesses` | {'int': 7769} |
| `chromeProfiles` | {'int': 7769} |
| `chromeRendererMaxPssKb` | {'int': 7769} |
| `chromeRendererPssKb` | {'int': 7769} |
| `chromeRenderers` | {'int': 7769} |
| `chromeTabs` | {'int': 7769} |
| `chromeTabsProbedProfiles` | {'int': 7769} |
| `chromeUtilityPssKb` | {'int': 7769} |
| `desktopPssKb` | {'int': 7769} |
| `hostPssKb` | {'int': 7769} |
| `kind` | {'str': 7769} |
| `memAvailableKb` | {'int': 7769} |
| `memTotalKb` | {'int': 7769} |
| `otherPssKb` | {'int': 7769} |
| `processes` | {'int': 7769} |
| `pssFallbackProcesses` | {'int': 7769} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7769} |
| `boundedLogPssKb` | {'int': 7769} |
| `boxNodeOtherPssKb` | {'int': 7769} |
| `cookiePersistPssKb` | {'int': 7769} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7769} |
| `execDaemonWindowProcesses` | {'int': 7769} |
| `execDaemonWindowPssKb` | {'int': 7769} |
| `kind` | {'str': 7769} |
| `playwrightServerPssKb` | {'int': 7769} |
| `playwrightWorkerPssKb` | {'int': 7769} |
| `sandHostPssKb` | {'int': 7769} |
| `sessionSyncPssKb` | {'int': 7769} |
| `supervisorPssKb` | {'int': 7769} |
| `uaGovernorPssKb` | {'int': 7769} |
| `unrecognizedNodeProcesses` | {'int': 7769} |
| `unrecognizedNodePssKb` | {'int': 7769} |
| `webBotAuthPssKb` | {'int': 7769} |
| `windowRouterPssKb` | {'int': 7769} |
| `xfcePanelPssKb` | {'int': 7769} |
| `xvfbPssKb` | {'int': 7769} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1732} |
| `kind` | {'str': 1732} |
| `source` | {'str': 1732} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7769 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
