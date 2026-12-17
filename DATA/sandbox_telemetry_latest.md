# sandbox_telemetry_parse — 2026-12-17 06:46:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4467893 lines=9717
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4356 |
| `process_role_sample` | 4356 |
| `store_fuse_start` | 995 |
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
| `chromeBrowserPssKb` | {'int': 4356} |
| `chromeGpuPssKb` | {'int': 4356} |
| `chromeOtherPssKb` | {'int': 4356} |
| `chromeProcesses` | {'int': 4356} |
| `chromeProfiles` | {'int': 4356} |
| `chromeRendererMaxPssKb` | {'int': 4356} |
| `chromeRendererPssKb` | {'int': 4356} |
| `chromeRenderers` | {'int': 4356} |
| `chromeTabs` | {'int': 4356} |
| `chromeTabsProbedProfiles` | {'int': 4356} |
| `chromeUtilityPssKb` | {'int': 4356} |
| `desktopPssKb` | {'int': 4356} |
| `hostPssKb` | {'int': 4356} |
| `kind` | {'str': 4356} |
| `memAvailableKb` | {'int': 4356} |
| `memTotalKb` | {'int': 4356} |
| `otherPssKb` | {'int': 4356} |
| `processes` | {'int': 4356} |
| `pssFallbackProcesses` | {'int': 4356} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4356} |
| `boundedLogPssKb` | {'int': 4356} |
| `boxNodeOtherPssKb` | {'int': 4356} |
| `cookiePersistPssKb` | {'int': 4356} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4356} |
| `execDaemonWindowProcesses` | {'int': 4356} |
| `execDaemonWindowPssKb` | {'int': 4356} |
| `kind` | {'str': 4356} |
| `playwrightServerPssKb` | {'int': 4356} |
| `playwrightWorkerPssKb` | {'int': 4356} |
| `sandHostPssKb` | {'int': 4356} |
| `sessionSyncPssKb` | {'int': 4356} |
| `supervisorPssKb` | {'int': 4356} |
| `uaGovernorPssKb` | {'int': 4356} |
| `unrecognizedNodeProcesses` | {'int': 4356} |
| `unrecognizedNodePssKb` | {'int': 4356} |
| `webBotAuthPssKb` | {'int': 4356} |
| `windowRouterPssKb` | {'int': 4356} |
| `xfcePanelPssKb` | {'int': 4356} |
| `xvfbPssKb` | {'int': 4356} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 995} |
| `kind` | {'str': 995} |
| `source` | {'str': 995} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4356 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
