# sandbox_telemetry_parse — 2026-12-15 00:01:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2047788 lines=4507
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1999 |
| `process_role_sample` | 1999 |
| `store_fuse_start` | 501 |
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
| `chromeBrowserPssKb` | {'int': 1999} |
| `chromeGpuPssKb` | {'int': 1999} |
| `chromeOtherPssKb` | {'int': 1999} |
| `chromeProcesses` | {'int': 1999} |
| `chromeProfiles` | {'int': 1999} |
| `chromeRendererMaxPssKb` | {'int': 1999} |
| `chromeRendererPssKb` | {'int': 1999} |
| `chromeRenderers` | {'int': 1999} |
| `chromeTabs` | {'int': 1999} |
| `chromeTabsProbedProfiles` | {'int': 1999} |
| `chromeUtilityPssKb` | {'int': 1999} |
| `desktopPssKb` | {'int': 1999} |
| `hostPssKb` | {'int': 1999} |
| `kind` | {'str': 1999} |
| `memAvailableKb` | {'int': 1999} |
| `memTotalKb` | {'int': 1999} |
| `otherPssKb` | {'int': 1999} |
| `processes` | {'int': 1999} |
| `pssFallbackProcesses` | {'int': 1999} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1999} |
| `boundedLogPssKb` | {'int': 1999} |
| `boxNodeOtherPssKb` | {'int': 1999} |
| `cookiePersistPssKb` | {'int': 1999} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1999} |
| `execDaemonWindowProcesses` | {'int': 1999} |
| `execDaemonWindowPssKb` | {'int': 1999} |
| `kind` | {'str': 1999} |
| `playwrightServerPssKb` | {'int': 1999} |
| `playwrightWorkerPssKb` | {'int': 1999} |
| `sandHostPssKb` | {'int': 1999} |
| `sessionSyncPssKb` | {'int': 1999} |
| `supervisorPssKb` | {'int': 1999} |
| `uaGovernorPssKb` | {'int': 1999} |
| `unrecognizedNodeProcesses` | {'int': 1999} |
| `unrecognizedNodePssKb` | {'int': 1999} |
| `webBotAuthPssKb` | {'int': 1999} |
| `windowRouterPssKb` | {'int': 1999} |
| `xfcePanelPssKb` | {'int': 1999} |
| `xvfbPssKb` | {'int': 1999} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 501} |
| `kind` | {'str': 501} |
| `source` | {'str': 501} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1999 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
