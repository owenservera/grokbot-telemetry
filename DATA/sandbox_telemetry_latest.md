# sandbox_telemetry_parse — 2026-12-17 02:46:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4285056 lines=9323
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4178 |
| `process_role_sample` | 4178 |
| `store_fuse_start` | 957 |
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
| `chromeBrowserPssKb` | {'int': 4178} |
| `chromeGpuPssKb` | {'int': 4178} |
| `chromeOtherPssKb` | {'int': 4178} |
| `chromeProcesses` | {'int': 4178} |
| `chromeProfiles` | {'int': 4178} |
| `chromeRendererMaxPssKb` | {'int': 4178} |
| `chromeRendererPssKb` | {'int': 4178} |
| `chromeRenderers` | {'int': 4178} |
| `chromeTabs` | {'int': 4178} |
| `chromeTabsProbedProfiles` | {'int': 4178} |
| `chromeUtilityPssKb` | {'int': 4178} |
| `desktopPssKb` | {'int': 4178} |
| `hostPssKb` | {'int': 4178} |
| `kind` | {'str': 4178} |
| `memAvailableKb` | {'int': 4178} |
| `memTotalKb` | {'int': 4178} |
| `otherPssKb` | {'int': 4178} |
| `processes` | {'int': 4178} |
| `pssFallbackProcesses` | {'int': 4178} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4178} |
| `boundedLogPssKb` | {'int': 4178} |
| `boxNodeOtherPssKb` | {'int': 4178} |
| `cookiePersistPssKb` | {'int': 4178} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4178} |
| `execDaemonWindowProcesses` | {'int': 4178} |
| `execDaemonWindowPssKb` | {'int': 4178} |
| `kind` | {'str': 4178} |
| `playwrightServerPssKb` | {'int': 4178} |
| `playwrightWorkerPssKb` | {'int': 4178} |
| `sandHostPssKb` | {'int': 4178} |
| `sessionSyncPssKb` | {'int': 4178} |
| `supervisorPssKb` | {'int': 4178} |
| `uaGovernorPssKb` | {'int': 4178} |
| `unrecognizedNodeProcesses` | {'int': 4178} |
| `unrecognizedNodePssKb` | {'int': 4178} |
| `webBotAuthPssKb` | {'int': 4178} |
| `windowRouterPssKb` | {'int': 4178} |
| `xfcePanelPssKb` | {'int': 4178} |
| `xvfbPssKb` | {'int': 4178} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 957} |
| `kind` | {'str': 957} |
| `source` | {'str': 957} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4178 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
