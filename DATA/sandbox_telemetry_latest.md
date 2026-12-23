# sandbox_telemetry_parse — 2026-12-23 06:30:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8298740 lines=17997
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8095 |
| `process_role_sample` | 8095 |
| `store_fuse_start` | 1795 |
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
| `chromeBrowserPssKb` | {'int': 8095} |
| `chromeGpuPssKb` | {'int': 8095} |
| `chromeOtherPssKb` | {'int': 8095} |
| `chromeProcesses` | {'int': 8095} |
| `chromeProfiles` | {'int': 8095} |
| `chromeRendererMaxPssKb` | {'int': 8095} |
| `chromeRendererPssKb` | {'int': 8095} |
| `chromeRenderers` | {'int': 8095} |
| `chromeTabs` | {'int': 8095} |
| `chromeTabsProbedProfiles` | {'int': 8095} |
| `chromeUtilityPssKb` | {'int': 8095} |
| `desktopPssKb` | {'int': 8095} |
| `hostPssKb` | {'int': 8095} |
| `kind` | {'str': 8095} |
| `memAvailableKb` | {'int': 8095} |
| `memTotalKb` | {'int': 8095} |
| `otherPssKb` | {'int': 8095} |
| `processes` | {'int': 8095} |
| `pssFallbackProcesses` | {'int': 8095} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8095} |
| `boundedLogPssKb` | {'int': 8095} |
| `boxNodeOtherPssKb` | {'int': 8095} |
| `cookiePersistPssKb` | {'int': 8095} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8095} |
| `execDaemonWindowProcesses` | {'int': 8095} |
| `execDaemonWindowPssKb` | {'int': 8095} |
| `kind` | {'str': 8095} |
| `playwrightServerPssKb` | {'int': 8095} |
| `playwrightWorkerPssKb` | {'int': 8095} |
| `sandHostPssKb` | {'int': 8095} |
| `sessionSyncPssKb` | {'int': 8095} |
| `supervisorPssKb` | {'int': 8095} |
| `uaGovernorPssKb` | {'int': 8095} |
| `unrecognizedNodeProcesses` | {'int': 8095} |
| `unrecognizedNodePssKb` | {'int': 8095} |
| `webBotAuthPssKb` | {'int': 8095} |
| `windowRouterPssKb` | {'int': 8095} |
| `xfcePanelPssKb` | {'int': 8095} |
| `xvfbPssKb` | {'int': 8095} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1795} |
| `kind` | {'str': 1795} |
| `source` | {'str': 1795} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8095 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
