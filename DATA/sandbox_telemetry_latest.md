# sandbox_telemetry_parse — 2026-12-15 10:42:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2507178 lines=5505
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2446 |
| `process_role_sample` | 2446 |
| `store_fuse_start` | 605 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2446} |
| `chromeGpuPssKb` | {'int': 2446} |
| `chromeOtherPssKb` | {'int': 2446} |
| `chromeProcesses` | {'int': 2446} |
| `chromeProfiles` | {'int': 2446} |
| `chromeRendererMaxPssKb` | {'int': 2446} |
| `chromeRendererPssKb` | {'int': 2446} |
| `chromeRenderers` | {'int': 2446} |
| `chromeTabs` | {'int': 2446} |
| `chromeTabsProbedProfiles` | {'int': 2446} |
| `chromeUtilityPssKb` | {'int': 2446} |
| `desktopPssKb` | {'int': 2446} |
| `hostPssKb` | {'int': 2446} |
| `kind` | {'str': 2446} |
| `memAvailableKb` | {'int': 2446} |
| `memTotalKb` | {'int': 2446} |
| `otherPssKb` | {'int': 2446} |
| `processes` | {'int': 2446} |
| `pssFallbackProcesses` | {'int': 2446} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2446} |
| `boundedLogPssKb` | {'int': 2446} |
| `boxNodeOtherPssKb` | {'int': 2446} |
| `cookiePersistPssKb` | {'int': 2446} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2446} |
| `execDaemonWindowProcesses` | {'int': 2446} |
| `execDaemonWindowPssKb` | {'int': 2446} |
| `kind` | {'str': 2446} |
| `playwrightServerPssKb` | {'int': 2446} |
| `playwrightWorkerPssKb` | {'int': 2446} |
| `sandHostPssKb` | {'int': 2446} |
| `sessionSyncPssKb` | {'int': 2446} |
| `supervisorPssKb` | {'int': 2446} |
| `uaGovernorPssKb` | {'int': 2446} |
| `unrecognizedNodeProcesses` | {'int': 2446} |
| `unrecognizedNodePssKb` | {'int': 2446} |
| `webBotAuthPssKb` | {'int': 2446} |
| `windowRouterPssKb` | {'int': 2446} |
| `xfcePanelPssKb` | {'int': 2446} |
| `xvfbPssKb` | {'int': 2446} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 605} |
| `kind` | {'str': 605} |
| `source` | {'str': 605} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2446 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
