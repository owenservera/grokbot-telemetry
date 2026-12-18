# sandbox_telemetry_parse — 2026-12-18 12:16:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5792102 lines=12561
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5649 |
| `process_role_sample` | 5649 |
| `store_fuse_start` | 1253 |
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
| `chromeBrowserPssKb` | {'int': 5649} |
| `chromeGpuPssKb` | {'int': 5649} |
| `chromeOtherPssKb` | {'int': 5649} |
| `chromeProcesses` | {'int': 5649} |
| `chromeProfiles` | {'int': 5649} |
| `chromeRendererMaxPssKb` | {'int': 5649} |
| `chromeRendererPssKb` | {'int': 5649} |
| `chromeRenderers` | {'int': 5649} |
| `chromeTabs` | {'int': 5649} |
| `chromeTabsProbedProfiles` | {'int': 5649} |
| `chromeUtilityPssKb` | {'int': 5649} |
| `desktopPssKb` | {'int': 5649} |
| `hostPssKb` | {'int': 5649} |
| `kind` | {'str': 5649} |
| `memAvailableKb` | {'int': 5649} |
| `memTotalKb` | {'int': 5649} |
| `otherPssKb` | {'int': 5649} |
| `processes` | {'int': 5649} |
| `pssFallbackProcesses` | {'int': 5649} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5649} |
| `boundedLogPssKb` | {'int': 5649} |
| `boxNodeOtherPssKb` | {'int': 5649} |
| `cookiePersistPssKb` | {'int': 5649} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5649} |
| `execDaemonWindowProcesses` | {'int': 5649} |
| `execDaemonWindowPssKb` | {'int': 5649} |
| `kind` | {'str': 5649} |
| `playwrightServerPssKb` | {'int': 5649} |
| `playwrightWorkerPssKb` | {'int': 5649} |
| `sandHostPssKb` | {'int': 5649} |
| `sessionSyncPssKb` | {'int': 5649} |
| `supervisorPssKb` | {'int': 5649} |
| `uaGovernorPssKb` | {'int': 5649} |
| `unrecognizedNodeProcesses` | {'int': 5649} |
| `unrecognizedNodePssKb` | {'int': 5649} |
| `webBotAuthPssKb` | {'int': 5649} |
| `windowRouterPssKb` | {'int': 5649} |
| `xfcePanelPssKb` | {'int': 5649} |
| `xvfbPssKb` | {'int': 5649} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1253} |
| `kind` | {'str': 1253} |
| `source` | {'str': 1253} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5649 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
