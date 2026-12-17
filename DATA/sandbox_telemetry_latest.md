# sandbox_telemetry_parse — 2026-12-17 09:31:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4604021 lines=10005
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4489 |
| `process_role_sample` | 4489 |
| `store_fuse_start` | 1017 |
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
| `chromeBrowserPssKb` | {'int': 4489} |
| `chromeGpuPssKb` | {'int': 4489} |
| `chromeOtherPssKb` | {'int': 4489} |
| `chromeProcesses` | {'int': 4489} |
| `chromeProfiles` | {'int': 4489} |
| `chromeRendererMaxPssKb` | {'int': 4489} |
| `chromeRendererPssKb` | {'int': 4489} |
| `chromeRenderers` | {'int': 4489} |
| `chromeTabs` | {'int': 4489} |
| `chromeTabsProbedProfiles` | {'int': 4489} |
| `chromeUtilityPssKb` | {'int': 4489} |
| `desktopPssKb` | {'int': 4489} |
| `hostPssKb` | {'int': 4489} |
| `kind` | {'str': 4489} |
| `memAvailableKb` | {'int': 4489} |
| `memTotalKb` | {'int': 4489} |
| `otherPssKb` | {'int': 4489} |
| `processes` | {'int': 4489} |
| `pssFallbackProcesses` | {'int': 4489} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4489} |
| `boundedLogPssKb` | {'int': 4489} |
| `boxNodeOtherPssKb` | {'int': 4489} |
| `cookiePersistPssKb` | {'int': 4489} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4489} |
| `execDaemonWindowProcesses` | {'int': 4489} |
| `execDaemonWindowPssKb` | {'int': 4489} |
| `kind` | {'str': 4489} |
| `playwrightServerPssKb` | {'int': 4489} |
| `playwrightWorkerPssKb` | {'int': 4489} |
| `sandHostPssKb` | {'int': 4489} |
| `sessionSyncPssKb` | {'int': 4489} |
| `supervisorPssKb` | {'int': 4489} |
| `uaGovernorPssKb` | {'int': 4489} |
| `unrecognizedNodeProcesses` | {'int': 4489} |
| `unrecognizedNodePssKb` | {'int': 4489} |
| `webBotAuthPssKb` | {'int': 4489} |
| `windowRouterPssKb` | {'int': 4489} |
| `xfcePanelPssKb` | {'int': 4489} |
| `xvfbPssKb` | {'int': 4489} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1017} |
| `kind` | {'str': 1017} |
| `source` | {'str': 1017} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4489 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
