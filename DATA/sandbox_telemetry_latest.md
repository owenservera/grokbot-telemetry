# sandbox_telemetry_parse — 2026-12-15 20:10:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2917556 lines=6398
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2845 |
| `process_role_sample` | 2845 |
| `store_fuse_start` | 698 |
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
| `chromeBrowserPssKb` | {'int': 2845} |
| `chromeGpuPssKb` | {'int': 2845} |
| `chromeOtherPssKb` | {'int': 2845} |
| `chromeProcesses` | {'int': 2845} |
| `chromeProfiles` | {'int': 2845} |
| `chromeRendererMaxPssKb` | {'int': 2845} |
| `chromeRendererPssKb` | {'int': 2845} |
| `chromeRenderers` | {'int': 2845} |
| `chromeTabs` | {'int': 2845} |
| `chromeTabsProbedProfiles` | {'int': 2845} |
| `chromeUtilityPssKb` | {'int': 2845} |
| `desktopPssKb` | {'int': 2845} |
| `hostPssKb` | {'int': 2845} |
| `kind` | {'str': 2845} |
| `memAvailableKb` | {'int': 2845} |
| `memTotalKb` | {'int': 2845} |
| `otherPssKb` | {'int': 2845} |
| `processes` | {'int': 2845} |
| `pssFallbackProcesses` | {'int': 2845} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2845} |
| `boundedLogPssKb` | {'int': 2845} |
| `boxNodeOtherPssKb` | {'int': 2845} |
| `cookiePersistPssKb` | {'int': 2845} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2845} |
| `execDaemonWindowProcesses` | {'int': 2845} |
| `execDaemonWindowPssKb` | {'int': 2845} |
| `kind` | {'str': 2845} |
| `playwrightServerPssKb` | {'int': 2845} |
| `playwrightWorkerPssKb` | {'int': 2845} |
| `sandHostPssKb` | {'int': 2845} |
| `sessionSyncPssKb` | {'int': 2845} |
| `supervisorPssKb` | {'int': 2845} |
| `uaGovernorPssKb` | {'int': 2845} |
| `unrecognizedNodeProcesses` | {'int': 2845} |
| `unrecognizedNodePssKb` | {'int': 2845} |
| `webBotAuthPssKb` | {'int': 2845} |
| `windowRouterPssKb` | {'int': 2845} |
| `xfcePanelPssKb` | {'int': 2845} |
| `xvfbPssKb` | {'int': 2845} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 698} |
| `kind` | {'str': 698} |
| `source` | {'str': 698} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2845 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
