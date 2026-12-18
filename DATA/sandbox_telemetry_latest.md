# sandbox_telemetry_parse — 2026-12-18 07:33:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5582807 lines=12111
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5444 |
| `process_role_sample` | 5444 |
| `store_fuse_start` | 1213 |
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
| `chromeBrowserPssKb` | {'int': 5444} |
| `chromeGpuPssKb` | {'int': 5444} |
| `chromeOtherPssKb` | {'int': 5444} |
| `chromeProcesses` | {'int': 5444} |
| `chromeProfiles` | {'int': 5444} |
| `chromeRendererMaxPssKb` | {'int': 5444} |
| `chromeRendererPssKb` | {'int': 5444} |
| `chromeRenderers` | {'int': 5444} |
| `chromeTabs` | {'int': 5444} |
| `chromeTabsProbedProfiles` | {'int': 5444} |
| `chromeUtilityPssKb` | {'int': 5444} |
| `desktopPssKb` | {'int': 5444} |
| `hostPssKb` | {'int': 5444} |
| `kind` | {'str': 5444} |
| `memAvailableKb` | {'int': 5444} |
| `memTotalKb` | {'int': 5444} |
| `otherPssKb` | {'int': 5444} |
| `processes` | {'int': 5444} |
| `pssFallbackProcesses` | {'int': 5444} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5444} |
| `boundedLogPssKb` | {'int': 5444} |
| `boxNodeOtherPssKb` | {'int': 5444} |
| `cookiePersistPssKb` | {'int': 5444} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5444} |
| `execDaemonWindowProcesses` | {'int': 5444} |
| `execDaemonWindowPssKb` | {'int': 5444} |
| `kind` | {'str': 5444} |
| `playwrightServerPssKb` | {'int': 5444} |
| `playwrightWorkerPssKb` | {'int': 5444} |
| `sandHostPssKb` | {'int': 5444} |
| `sessionSyncPssKb` | {'int': 5444} |
| `supervisorPssKb` | {'int': 5444} |
| `uaGovernorPssKb` | {'int': 5444} |
| `unrecognizedNodeProcesses` | {'int': 5444} |
| `unrecognizedNodePssKb` | {'int': 5444} |
| `webBotAuthPssKb` | {'int': 5444} |
| `windowRouterPssKb` | {'int': 5444} |
| `xfcePanelPssKb` | {'int': 5444} |
| `xvfbPssKb` | {'int': 5444} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1213} |
| `kind` | {'str': 1213} |
| `source` | {'str': 1213} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5444 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
