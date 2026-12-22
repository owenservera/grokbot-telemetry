# sandbox_telemetry_parse — 2026-12-22 18:53:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7812763 lines=16949
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7622 |
| `process_role_sample` | 7622 |
| `store_fuse_start` | 1693 |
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
| `chromeBrowserPssKb` | {'int': 7622} |
| `chromeGpuPssKb` | {'int': 7622} |
| `chromeOtherPssKb` | {'int': 7622} |
| `chromeProcesses` | {'int': 7622} |
| `chromeProfiles` | {'int': 7622} |
| `chromeRendererMaxPssKb` | {'int': 7622} |
| `chromeRendererPssKb` | {'int': 7622} |
| `chromeRenderers` | {'int': 7622} |
| `chromeTabs` | {'int': 7622} |
| `chromeTabsProbedProfiles` | {'int': 7622} |
| `chromeUtilityPssKb` | {'int': 7622} |
| `desktopPssKb` | {'int': 7622} |
| `hostPssKb` | {'int': 7622} |
| `kind` | {'str': 7622} |
| `memAvailableKb` | {'int': 7622} |
| `memTotalKb` | {'int': 7622} |
| `otherPssKb` | {'int': 7622} |
| `processes` | {'int': 7622} |
| `pssFallbackProcesses` | {'int': 7622} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7622} |
| `boundedLogPssKb` | {'int': 7622} |
| `boxNodeOtherPssKb` | {'int': 7622} |
| `cookiePersistPssKb` | {'int': 7622} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7622} |
| `execDaemonWindowProcesses` | {'int': 7622} |
| `execDaemonWindowPssKb` | {'int': 7622} |
| `kind` | {'str': 7622} |
| `playwrightServerPssKb` | {'int': 7622} |
| `playwrightWorkerPssKb` | {'int': 7622} |
| `sandHostPssKb` | {'int': 7622} |
| `sessionSyncPssKb` | {'int': 7622} |
| `supervisorPssKb` | {'int': 7622} |
| `uaGovernorPssKb` | {'int': 7622} |
| `unrecognizedNodeProcesses` | {'int': 7622} |
| `unrecognizedNodePssKb` | {'int': 7622} |
| `webBotAuthPssKb` | {'int': 7622} |
| `windowRouterPssKb` | {'int': 7622} |
| `xfcePanelPssKb` | {'int': 7622} |
| `xvfbPssKb` | {'int': 7622} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1693} |
| `kind` | {'str': 1693} |
| `source` | {'str': 1693} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7622 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
