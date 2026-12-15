# sandbox_telemetry_parse — 2026-12-15 17:22:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2791213 lines=6126
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2722 |
| `process_role_sample` | 2722 |
| `store_fuse_start` | 672 |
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
| `chromeBrowserPssKb` | {'int': 2722} |
| `chromeGpuPssKb` | {'int': 2722} |
| `chromeOtherPssKb` | {'int': 2722} |
| `chromeProcesses` | {'int': 2722} |
| `chromeProfiles` | {'int': 2722} |
| `chromeRendererMaxPssKb` | {'int': 2722} |
| `chromeRendererPssKb` | {'int': 2722} |
| `chromeRenderers` | {'int': 2722} |
| `chromeTabs` | {'int': 2722} |
| `chromeTabsProbedProfiles` | {'int': 2722} |
| `chromeUtilityPssKb` | {'int': 2722} |
| `desktopPssKb` | {'int': 2722} |
| `hostPssKb` | {'int': 2722} |
| `kind` | {'str': 2722} |
| `memAvailableKb` | {'int': 2722} |
| `memTotalKb` | {'int': 2722} |
| `otherPssKb` | {'int': 2722} |
| `processes` | {'int': 2722} |
| `pssFallbackProcesses` | {'int': 2722} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2722} |
| `boundedLogPssKb` | {'int': 2722} |
| `boxNodeOtherPssKb` | {'int': 2722} |
| `cookiePersistPssKb` | {'int': 2722} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2722} |
| `execDaemonWindowProcesses` | {'int': 2722} |
| `execDaemonWindowPssKb` | {'int': 2722} |
| `kind` | {'str': 2722} |
| `playwrightServerPssKb` | {'int': 2722} |
| `playwrightWorkerPssKb` | {'int': 2722} |
| `sandHostPssKb` | {'int': 2722} |
| `sessionSyncPssKb` | {'int': 2722} |
| `supervisorPssKb` | {'int': 2722} |
| `uaGovernorPssKb` | {'int': 2722} |
| `unrecognizedNodeProcesses` | {'int': 2722} |
| `unrecognizedNodePssKb` | {'int': 2722} |
| `webBotAuthPssKb` | {'int': 2722} |
| `windowRouterPssKb` | {'int': 2722} |
| `xfcePanelPssKb` | {'int': 2722} |
| `xvfbPssKb` | {'int': 2722} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 672} |
| `kind` | {'str': 672} |
| `source` | {'str': 672} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2722 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
