# sandbox_telemetry_parse — 2026-12-23 02:17:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8106506 lines=17593
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7907 |
| `process_role_sample` | 7907 |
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
| `chromeBrowserPssKb` | {'int': 7907} |
| `chromeGpuPssKb` | {'int': 7907} |
| `chromeOtherPssKb` | {'int': 7907} |
| `chromeProcesses` | {'int': 7907} |
| `chromeProfiles` | {'int': 7907} |
| `chromeRendererMaxPssKb` | {'int': 7907} |
| `chromeRendererPssKb` | {'int': 7907} |
| `chromeRenderers` | {'int': 7907} |
| `chromeTabs` | {'int': 7907} |
| `chromeTabsProbedProfiles` | {'int': 7907} |
| `chromeUtilityPssKb` | {'int': 7907} |
| `desktopPssKb` | {'int': 7907} |
| `hostPssKb` | {'int': 7907} |
| `kind` | {'str': 7907} |
| `memAvailableKb` | {'int': 7907} |
| `memTotalKb` | {'int': 7907} |
| `otherPssKb` | {'int': 7907} |
| `processes` | {'int': 7907} |
| `pssFallbackProcesses` | {'int': 7907} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7907} |
| `boundedLogPssKb` | {'int': 7907} |
| `boxNodeOtherPssKb` | {'int': 7907} |
| `cookiePersistPssKb` | {'int': 7907} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7907} |
| `execDaemonWindowProcesses` | {'int': 7907} |
| `execDaemonWindowPssKb` | {'int': 7907} |
| `kind` | {'str': 7907} |
| `playwrightServerPssKb` | {'int': 7907} |
| `playwrightWorkerPssKb` | {'int': 7907} |
| `sandHostPssKb` | {'int': 7907} |
| `sessionSyncPssKb` | {'int': 7907} |
| `supervisorPssKb` | {'int': 7907} |
| `uaGovernorPssKb` | {'int': 7907} |
| `unrecognizedNodeProcesses` | {'int': 7907} |
| `unrecognizedNodePssKb` | {'int': 7907} |
| `webBotAuthPssKb` | {'int': 7907} |
| `windowRouterPssKb` | {'int': 7907} |
| `xfcePanelPssKb` | {'int': 7907} |
| `xvfbPssKb` | {'int': 7907} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1767} |
| `kind` | {'str': 1767} |
| `source` | {'str': 1767} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7907 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
