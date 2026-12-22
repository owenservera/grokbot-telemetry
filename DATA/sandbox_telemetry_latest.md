# sandbox_telemetry_parse — 2026-12-22 08:59:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7418595 lines=16091
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7239 |
| `process_role_sample` | 7239 |
| `store_fuse_start` | 1601 |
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
| `chromeBrowserPssKb` | {'int': 7239} |
| `chromeGpuPssKb` | {'int': 7239} |
| `chromeOtherPssKb` | {'int': 7239} |
| `chromeProcesses` | {'int': 7239} |
| `chromeProfiles` | {'int': 7239} |
| `chromeRendererMaxPssKb` | {'int': 7239} |
| `chromeRendererPssKb` | {'int': 7239} |
| `chromeRenderers` | {'int': 7239} |
| `chromeTabs` | {'int': 7239} |
| `chromeTabsProbedProfiles` | {'int': 7239} |
| `chromeUtilityPssKb` | {'int': 7239} |
| `desktopPssKb` | {'int': 7239} |
| `hostPssKb` | {'int': 7239} |
| `kind` | {'str': 7239} |
| `memAvailableKb` | {'int': 7239} |
| `memTotalKb` | {'int': 7239} |
| `otherPssKb` | {'int': 7239} |
| `processes` | {'int': 7239} |
| `pssFallbackProcesses` | {'int': 7239} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7239} |
| `boundedLogPssKb` | {'int': 7239} |
| `boxNodeOtherPssKb` | {'int': 7239} |
| `cookiePersistPssKb` | {'int': 7239} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7239} |
| `execDaemonWindowProcesses` | {'int': 7239} |
| `execDaemonWindowPssKb` | {'int': 7239} |
| `kind` | {'str': 7239} |
| `playwrightServerPssKb` | {'int': 7239} |
| `playwrightWorkerPssKb` | {'int': 7239} |
| `sandHostPssKb` | {'int': 7239} |
| `sessionSyncPssKb` | {'int': 7239} |
| `supervisorPssKb` | {'int': 7239} |
| `uaGovernorPssKb` | {'int': 7239} |
| `unrecognizedNodeProcesses` | {'int': 7239} |
| `unrecognizedNodePssKb` | {'int': 7239} |
| `webBotAuthPssKb` | {'int': 7239} |
| `windowRouterPssKb` | {'int': 7239} |
| `xfcePanelPssKb` | {'int': 7239} |
| `xvfbPssKb` | {'int': 7239} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1601} |
| `kind` | {'str': 1601} |
| `source` | {'str': 1601} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7239 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
