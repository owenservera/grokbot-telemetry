# sandbox_telemetry_parse — 2026-12-18 20:42:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6124219 lines=13291
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5973 |
| `process_role_sample` | 5973 |
| `store_fuse_start` | 1335 |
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
| `chromeBrowserPssKb` | {'int': 5973} |
| `chromeGpuPssKb` | {'int': 5973} |
| `chromeOtherPssKb` | {'int': 5973} |
| `chromeProcesses` | {'int': 5973} |
| `chromeProfiles` | {'int': 5973} |
| `chromeRendererMaxPssKb` | {'int': 5973} |
| `chromeRendererPssKb` | {'int': 5973} |
| `chromeRenderers` | {'int': 5973} |
| `chromeTabs` | {'int': 5973} |
| `chromeTabsProbedProfiles` | {'int': 5973} |
| `chromeUtilityPssKb` | {'int': 5973} |
| `desktopPssKb` | {'int': 5973} |
| `hostPssKb` | {'int': 5973} |
| `kind` | {'str': 5973} |
| `memAvailableKb` | {'int': 5973} |
| `memTotalKb` | {'int': 5973} |
| `otherPssKb` | {'int': 5973} |
| `processes` | {'int': 5973} |
| `pssFallbackProcesses` | {'int': 5973} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5973} |
| `boundedLogPssKb` | {'int': 5973} |
| `boxNodeOtherPssKb` | {'int': 5973} |
| `cookiePersistPssKb` | {'int': 5973} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5973} |
| `execDaemonWindowProcesses` | {'int': 5973} |
| `execDaemonWindowPssKb` | {'int': 5973} |
| `kind` | {'str': 5973} |
| `playwrightServerPssKb` | {'int': 5973} |
| `playwrightWorkerPssKb` | {'int': 5973} |
| `sandHostPssKb` | {'int': 5973} |
| `sessionSyncPssKb` | {'int': 5973} |
| `supervisorPssKb` | {'int': 5973} |
| `uaGovernorPssKb` | {'int': 5973} |
| `unrecognizedNodeProcesses` | {'int': 5973} |
| `unrecognizedNodePssKb` | {'int': 5973} |
| `webBotAuthPssKb` | {'int': 5973} |
| `windowRouterPssKb` | {'int': 5973} |
| `xfcePanelPssKb` | {'int': 5973} |
| `xvfbPssKb` | {'int': 5973} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1335} |
| `kind` | {'str': 1335} |
| `source` | {'str': 1335} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5973 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
