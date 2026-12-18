# sandbox_telemetry_parse — 2026-12-18 09:54:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5690841 lines=12342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5550 |
| `process_role_sample` | 5550 |
| `store_fuse_start` | 1232 |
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
| `chromeBrowserPssKb` | {'int': 5550} |
| `chromeGpuPssKb` | {'int': 5550} |
| `chromeOtherPssKb` | {'int': 5550} |
| `chromeProcesses` | {'int': 5550} |
| `chromeProfiles` | {'int': 5550} |
| `chromeRendererMaxPssKb` | {'int': 5550} |
| `chromeRendererPssKb` | {'int': 5550} |
| `chromeRenderers` | {'int': 5550} |
| `chromeTabs` | {'int': 5550} |
| `chromeTabsProbedProfiles` | {'int': 5550} |
| `chromeUtilityPssKb` | {'int': 5550} |
| `desktopPssKb` | {'int': 5550} |
| `hostPssKb` | {'int': 5550} |
| `kind` | {'str': 5550} |
| `memAvailableKb` | {'int': 5550} |
| `memTotalKb` | {'int': 5550} |
| `otherPssKb` | {'int': 5550} |
| `processes` | {'int': 5550} |
| `pssFallbackProcesses` | {'int': 5550} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5550} |
| `boundedLogPssKb` | {'int': 5550} |
| `boxNodeOtherPssKb` | {'int': 5550} |
| `cookiePersistPssKb` | {'int': 5550} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5550} |
| `execDaemonWindowProcesses` | {'int': 5550} |
| `execDaemonWindowPssKb` | {'int': 5550} |
| `kind` | {'str': 5550} |
| `playwrightServerPssKb` | {'int': 5550} |
| `playwrightWorkerPssKb` | {'int': 5550} |
| `sandHostPssKb` | {'int': 5550} |
| `sessionSyncPssKb` | {'int': 5550} |
| `supervisorPssKb` | {'int': 5550} |
| `uaGovernorPssKb` | {'int': 5550} |
| `unrecognizedNodeProcesses` | {'int': 5550} |
| `unrecognizedNodePssKb` | {'int': 5550} |
| `webBotAuthPssKb` | {'int': 5550} |
| `windowRouterPssKb` | {'int': 5550} |
| `xfcePanelPssKb` | {'int': 5550} |
| `xvfbPssKb` | {'int': 5550} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1232} |
| `kind` | {'str': 1232} |
| `source` | {'str': 1232} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5550 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
