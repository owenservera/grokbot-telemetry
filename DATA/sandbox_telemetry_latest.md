# sandbox_telemetry_parse — 2026-12-17 14:09:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4818401 lines=10464
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4698 |
| `process_role_sample` | 4698 |
| `store_fuse_start` | 1058 |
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
| `chromeBrowserPssKb` | {'int': 4698} |
| `chromeGpuPssKb` | {'int': 4698} |
| `chromeOtherPssKb` | {'int': 4698} |
| `chromeProcesses` | {'int': 4698} |
| `chromeProfiles` | {'int': 4698} |
| `chromeRendererMaxPssKb` | {'int': 4698} |
| `chromeRendererPssKb` | {'int': 4698} |
| `chromeRenderers` | {'int': 4698} |
| `chromeTabs` | {'int': 4698} |
| `chromeTabsProbedProfiles` | {'int': 4698} |
| `chromeUtilityPssKb` | {'int': 4698} |
| `desktopPssKb` | {'int': 4698} |
| `hostPssKb` | {'int': 4698} |
| `kind` | {'str': 4698} |
| `memAvailableKb` | {'int': 4698} |
| `memTotalKb` | {'int': 4698} |
| `otherPssKb` | {'int': 4698} |
| `processes` | {'int': 4698} |
| `pssFallbackProcesses` | {'int': 4698} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4698} |
| `boundedLogPssKb` | {'int': 4698} |
| `boxNodeOtherPssKb` | {'int': 4698} |
| `cookiePersistPssKb` | {'int': 4698} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4698} |
| `execDaemonWindowProcesses` | {'int': 4698} |
| `execDaemonWindowPssKb` | {'int': 4698} |
| `kind` | {'str': 4698} |
| `playwrightServerPssKb` | {'int': 4698} |
| `playwrightWorkerPssKb` | {'int': 4698} |
| `sandHostPssKb` | {'int': 4698} |
| `sessionSyncPssKb` | {'int': 4698} |
| `supervisorPssKb` | {'int': 4698} |
| `uaGovernorPssKb` | {'int': 4698} |
| `unrecognizedNodeProcesses` | {'int': 4698} |
| `unrecognizedNodePssKb` | {'int': 4698} |
| `webBotAuthPssKb` | {'int': 4698} |
| `windowRouterPssKb` | {'int': 4698} |
| `xfcePanelPssKb` | {'int': 4698} |
| `xvfbPssKb` | {'int': 4698} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1058} |
| `kind` | {'str': 1058} |
| `source` | {'str': 1058} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4698 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
