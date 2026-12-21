# sandbox_telemetry_parse — 2026-12-21 22:14:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6965829 lines=15103
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6797 |
| `process_role_sample` | 6797 |
| `store_fuse_start` | 1497 |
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
| `chromeBrowserPssKb` | {'int': 6797} |
| `chromeGpuPssKb` | {'int': 6797} |
| `chromeOtherPssKb` | {'int': 6797} |
| `chromeProcesses` | {'int': 6797} |
| `chromeProfiles` | {'int': 6797} |
| `chromeRendererMaxPssKb` | {'int': 6797} |
| `chromeRendererPssKb` | {'int': 6797} |
| `chromeRenderers` | {'int': 6797} |
| `chromeTabs` | {'int': 6797} |
| `chromeTabsProbedProfiles` | {'int': 6797} |
| `chromeUtilityPssKb` | {'int': 6797} |
| `desktopPssKb` | {'int': 6797} |
| `hostPssKb` | {'int': 6797} |
| `kind` | {'str': 6797} |
| `memAvailableKb` | {'int': 6797} |
| `memTotalKb` | {'int': 6797} |
| `otherPssKb` | {'int': 6797} |
| `processes` | {'int': 6797} |
| `pssFallbackProcesses` | {'int': 6797} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6797} |
| `boundedLogPssKb` | {'int': 6797} |
| `boxNodeOtherPssKb` | {'int': 6797} |
| `cookiePersistPssKb` | {'int': 6797} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6797} |
| `execDaemonWindowProcesses` | {'int': 6797} |
| `execDaemonWindowPssKb` | {'int': 6797} |
| `kind` | {'str': 6797} |
| `playwrightServerPssKb` | {'int': 6797} |
| `playwrightWorkerPssKb` | {'int': 6797} |
| `sandHostPssKb` | {'int': 6797} |
| `sessionSyncPssKb` | {'int': 6797} |
| `supervisorPssKb` | {'int': 6797} |
| `uaGovernorPssKb` | {'int': 6797} |
| `unrecognizedNodeProcesses` | {'int': 6797} |
| `unrecognizedNodePssKb` | {'int': 6797} |
| `webBotAuthPssKb` | {'int': 6797} |
| `windowRouterPssKb` | {'int': 6797} |
| `xfcePanelPssKb` | {'int': 6797} |
| `xvfbPssKb` | {'int': 6797} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1497} |
| `kind` | {'str': 1497} |
| `source` | {'str': 1497} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6797 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
