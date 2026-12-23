# sandbox_telemetry_parse — 2026-12-23 04:29:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8205809 lines=17803
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8004 |
| `process_role_sample` | 8004 |
| `store_fuse_start` | 1783 |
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
| `chromeBrowserPssKb` | {'int': 8004} |
| `chromeGpuPssKb` | {'int': 8004} |
| `chromeOtherPssKb` | {'int': 8004} |
| `chromeProcesses` | {'int': 8004} |
| `chromeProfiles` | {'int': 8004} |
| `chromeRendererMaxPssKb` | {'int': 8004} |
| `chromeRendererPssKb` | {'int': 8004} |
| `chromeRenderers` | {'int': 8004} |
| `chromeTabs` | {'int': 8004} |
| `chromeTabsProbedProfiles` | {'int': 8004} |
| `chromeUtilityPssKb` | {'int': 8004} |
| `desktopPssKb` | {'int': 8004} |
| `hostPssKb` | {'int': 8004} |
| `kind` | {'str': 8004} |
| `memAvailableKb` | {'int': 8004} |
| `memTotalKb` | {'int': 8004} |
| `otherPssKb` | {'int': 8004} |
| `processes` | {'int': 8004} |
| `pssFallbackProcesses` | {'int': 8004} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8004} |
| `boundedLogPssKb` | {'int': 8004} |
| `boxNodeOtherPssKb` | {'int': 8004} |
| `cookiePersistPssKb` | {'int': 8004} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8004} |
| `execDaemonWindowProcesses` | {'int': 8004} |
| `execDaemonWindowPssKb` | {'int': 8004} |
| `kind` | {'str': 8004} |
| `playwrightServerPssKb` | {'int': 8004} |
| `playwrightWorkerPssKb` | {'int': 8004} |
| `sandHostPssKb` | {'int': 8004} |
| `sessionSyncPssKb` | {'int': 8004} |
| `supervisorPssKb` | {'int': 8004} |
| `uaGovernorPssKb` | {'int': 8004} |
| `unrecognizedNodeProcesses` | {'int': 8004} |
| `unrecognizedNodePssKb` | {'int': 8004} |
| `webBotAuthPssKb` | {'int': 8004} |
| `windowRouterPssKb` | {'int': 8004} |
| `xfcePanelPssKb` | {'int': 8004} |
| `xvfbPssKb` | {'int': 8004} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1783} |
| `kind` | {'str': 1783} |
| `source` | {'str': 1783} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8004 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
