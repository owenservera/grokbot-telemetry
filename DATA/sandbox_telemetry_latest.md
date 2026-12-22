# sandbox_telemetry_parse — 2026-12-22 17:14:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7744891 lines=16802
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7556 |
| `process_role_sample` | 7556 |
| `store_fuse_start` | 1678 |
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
| `chromeBrowserPssKb` | {'int': 7556} |
| `chromeGpuPssKb` | {'int': 7556} |
| `chromeOtherPssKb` | {'int': 7556} |
| `chromeProcesses` | {'int': 7556} |
| `chromeProfiles` | {'int': 7556} |
| `chromeRendererMaxPssKb` | {'int': 7556} |
| `chromeRendererPssKb` | {'int': 7556} |
| `chromeRenderers` | {'int': 7556} |
| `chromeTabs` | {'int': 7556} |
| `chromeTabsProbedProfiles` | {'int': 7556} |
| `chromeUtilityPssKb` | {'int': 7556} |
| `desktopPssKb` | {'int': 7556} |
| `hostPssKb` | {'int': 7556} |
| `kind` | {'str': 7556} |
| `memAvailableKb` | {'int': 7556} |
| `memTotalKb` | {'int': 7556} |
| `otherPssKb` | {'int': 7556} |
| `processes` | {'int': 7556} |
| `pssFallbackProcesses` | {'int': 7556} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7556} |
| `boundedLogPssKb` | {'int': 7556} |
| `boxNodeOtherPssKb` | {'int': 7556} |
| `cookiePersistPssKb` | {'int': 7556} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7556} |
| `execDaemonWindowProcesses` | {'int': 7556} |
| `execDaemonWindowPssKb` | {'int': 7556} |
| `kind` | {'str': 7556} |
| `playwrightServerPssKb` | {'int': 7556} |
| `playwrightWorkerPssKb` | {'int': 7556} |
| `sandHostPssKb` | {'int': 7556} |
| `sessionSyncPssKb` | {'int': 7556} |
| `supervisorPssKb` | {'int': 7556} |
| `uaGovernorPssKb` | {'int': 7556} |
| `unrecognizedNodeProcesses` | {'int': 7556} |
| `unrecognizedNodePssKb` | {'int': 7556} |
| `webBotAuthPssKb` | {'int': 7556} |
| `windowRouterPssKb` | {'int': 7556} |
| `xfcePanelPssKb` | {'int': 7556} |
| `xvfbPssKb` | {'int': 7556} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1678} |
| `kind` | {'str': 1678} |
| `source` | {'str': 1678} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7556 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
